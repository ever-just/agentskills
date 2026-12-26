---
name: ssm-chunked-data-pull
description: Run read-only commands on a production EC2 box through AWS SSM Run Command (no SSH, no open port) and bring back more data than SSM will return in one call, by base64-wrapping each script, tarring the result on the box, and reading it back in fixed-size chunks that are checksummed on both ends. Use when you have AWS credentials and an SSM-managed instance but no SSH key, when you need a database dump, CSV export or logs from a container on that box, when get-command-invocation output is cut off, or when a chunked pull decodes to a corrupt archive.
---

# SSM chunked data pull

## The problem

`aws ssm send-command` with `AWS-RunShellScript` gives you a shell on an
SSM-managed instance without SSH. Two limits make it awkward for pulling data:

1. **Output is truncated.** `get-command-invocation` returns at most
   **24,000 characters** of `StandardOutputContent`. Anything longer is cut
   silently (no error, just a short string).
2. **Quoting is brutal.** The script travels inside a JSON `--parameters`
   string, inside your local shell. SQL with quotes, `$`, pipes and newlines
   breaks in ways that are hard to see.

Sibling skill: if the box has no SSM agent, use `ec2-instance-connect-data-pull`
(SSH with a 60 second pushed key) instead.

## Approach

1. Wrap every script in base64 so nothing needs escaping.
2. On the box, write all output to files, then `tar czf` and `base64 -w0` once.
3. Read the base64 back with `cut -c START-END` in chunks under 24,000 chars
   (23,000 is a safe size).
4. Checksum every chunk on the box and locally; refetch only the chunks that differ.
5. Decode, untar, and work on the files locally.

Prefer S3 when it exists: if the instance role can write to a bucket you can
read, `send-command --output-s3-bucket-name <bucket> --output-s3-key-prefix <prefix>`
stores the full output with no truncation, and you skip steps 3 and 4.

## The runner (one command, polled to completion)

```bash
IID=<instance-id>
box_run() {   # usage: box_run "<script text>" [timeout_seconds]
  local b64 f id st
  b64=$(printf '%s' "$1" | base64 | tr -d '\n')
  f="/tmp/ssm_cmd_$(date +%s)_$RANDOM.sh"          # UNIQUE per call, see pitfalls
  id=$(aws ssm send-command --instance-ids "$IID" \
        --document-name AWS-RunShellScript --comment readonly-pull \
        --parameters "{\"commands\":[\"echo $b64 | base64 -d > $f && bash $f; rc=\$?; rm -f $f; exit \$rc\"],\"executionTimeout\":[\"${2:-120}\"]}" \
        --query Command.CommandId --output text)
  while :; do
    sleep 2
    st=$(aws ssm get-command-invocation --command-id "$id" --instance-id "$IID" \
          --query Status --output text 2>/dev/null) || continue   # InvocationDoesNotExist for the first second or two
    case "$st" in Pending|InProgress|Delayed) continue;; esac
    aws ssm get-command-invocation --command-id "$id" --instance-id "$IID" \
      --query StandardOutputContent --output text
    [ "$st" = Success ] || echo "STATUS=$st" >&2
    return
  done
}
```

`aws ssm wait command-executed --command-id "$id" --instance-id "$IID"` also
works, but it exits non-zero on any failed status and gives up after about 100
seconds, so a loop is easier to reason about for long dumps.

## Step by step

**1. Discover read-only** (each output well under 24,000 chars):

```bash
box_run "docker ps --format '{{.Names}} {{.Status}}'"
box_run "cd <compose-dir> && docker compose exec -T <db-service> psql -U <user> -d <db> -At -c \"select relname, n_live_tup from pg_stat_user_tables order by 2 desc limit 50\""
```

**2. Dump to files on the box, then bundle once:**

```bash
script='set -e; rm -rf /tmp/pull; mkdir -p /tmp/pull; cd <compose-dir>
docker compose exec -T <db-service> psql -U <user> -d <db> -v ON_ERROR_STOP=1 \
  -c "copy (select id, created_at, status from <table>) to stdout with csv header" > /tmp/pull/<table>.csv || echo FAIL <table>
cd /tmp && tar czf pull.tgz pull && base64 -w0 pull.tgz > pull.b64 && wc -c < pull.b64'
TOTAL=$(box_run "$script" 300 | tr -d '[:space:]')
```

Use `|| echo FAIL <name>` per table so one bad column does not abort the
bundle. Select only the columns you need and trim free text with
`left(col, 300)`; it keeps the archive small and keeps personal data out.

**3. Pull chunks** (sequential is safest; see pitfall 1 before going parallel):

```bash
CH=23000; N=$(( (TOTAL + CH - 1) / CH )); mkdir -p pull && : > pull/all.b64
for i in $(seq 0 $((N-1))); do
  box_run "cut -c $((i*CH+1))-$(((i+1)*CH)) /tmp/pull.b64" > pull/p$i
done
```

**4. Verify every chunk before decoding:**

```bash
box_run "for i in \$(seq 0 $((N-1))); do cut -c \$((i*$CH+1))-\$(((i+1)*$CH)) /tmp/pull.b64 | md5sum | cut -c1-8; done" > remote.sums
for i in $(seq 0 $((N-1))); do tr -d '\n' < pull/p$i | md5 -q | cut -c1-8; done > local.sums   # md5sum on Linux
diff <(cat -n remote.sums) <(cat -n local.sums)     # any line shown = chunk to refetch
```

Refetch only the differing indexes, then:

```bash
for i in $(seq 0 $((N-1))); do tr -d '\n' < pull/p$i; done > pull/all.b64
base64 -d -i pull/all.b64 -o pull/pull.tgz && tar xzf pull/pull.tgz -C pull   # macOS flags; Linux: base64 -d pull/all.b64 > ...
```

**5. Clean up the box:** `box_run "rm -rf /tmp/pull /tmp/pull.tgz /tmp/pull.b64"`.

## Pitfalls actually hit

1. **Parallel calls sharing one temp script file corrupt chunks silently.**
   The first version wrote every script to a fixed `/tmp/cmd.sh` and fetched 8
   chunks at once. Concurrent commands overwrote each other's script, so some
   calls ran a *different* chunk's `cut`. Every chunk still had the right
   length, so a length check passed, and the archive failed to decode. Fix:
   a unique temp filename per call (and delete it after), plus the per-chunk
   checksum comparison. With both in place, 4 to 8 parallel fetches are fine.
2. **Length checks are not integrity checks.** Compare checksums per chunk;
   a whole-file checksum only tells you *that* it broke, not *which* chunk.
3. **Trailing newlines.** SSM appends a newline to output; `tr -d '\n'` each
   chunk before joining and before hashing, on both sides.
4. **`InvocationDoesNotExist`** right after `send-command` is normal; retry.
5. **macOS `base64`** decodes with `-d -i in -o out`, not `base64 -d file`.
6. **Do not leave dumps on the box.** Remove the temp directory and bundle at the end.

## Guardrails

- Read-only: only `select`/`copy ... to stdout`, `docker ps`, `cat` of logs. No
  writes, restarts or migrations through this path.
- Select the minimum columns; mask emails (`split_part(email,'@',2)`) unless the
  task really needs the full value.
- Every `send-command` is logged in SSM history with its `--comment`; use a
  comment that says what the pull was for.

## Verify

- `diff` of remote and local chunk sums is empty.
- `tar tzf` lists every expected file; `head -1` of each CSV shows the header;
  no `FAIL <name>` lines in the bundle step output.
