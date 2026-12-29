---
name: dark-start-disaster-recovery
description: Restore a whole multi-container product from backup onto a different server and bring it back without it emailing, charging, publishing or "repairing" anything by surprise. Covers a dark start (background jobs, webhooks and schedulers held off), restore checks by per-table row count, private testing of every hostname before DNS moves, sharing a host with another live service, canary cutover, and releasing each hold one at a time. Use when a server or cloud account is lost, suspended or being abandoned, when the user says "restore from backup", "move prod to another box", "disaster recovery", "bring the site back up somewhere else", or before starting any restored copy of a production system that has schedulers or payment webhooks.
---

# Dark start disaster recovery

## The problem

Restoring the data is the easy half. A restored production system wakes up with old state and working
credentials, and it immediately does what production does: sends overdue notices, processes a pile of
retried payment events, publishes scheduled posts, and "repairs" DNS back to the server that died.

So start it **dark**: serving requests privately, with every outbound side effect held. Prove the data,
prove the hostnames, move traffic, then release the holds one at a time.

Related: `odoo-bluegreen-zero-downtime` (same host, planned swap), `deployment-testing` and
`web-deploy-verification` (checks after cutover), `production-revert-discipline` (undoing a change).

## 1. List every side effect before starting anything

Search the source of **every app in the product**, not only the main one. A dashboard or admin app often has
its own scheduler, and it is the one that gets missed.

```bash
grep -rnE "setInterval|cron|schedule\(|new Worker|Queue\(|sendEmail|webhook" <repo>/apps --include='*.ts' | head -50
```

Fill in a hold table. An empty "how held" cell means you are not ready to start.

| Side effect | App | How held | How released |
|---|---|---|---|
| Background jobs | api | role set to API only | role set to all |
| Payment webhooks in | proxy | 503 on the webhook path | remove the block |
| Scheduled publishing | dashboard | jobs flag false | jobs flag true |
| Infrastructure repair jobs | api | same role switch | only after its expected address is updated |

Do not trust a hold because the setting exists. Read the code that consumes it.

## 2. Get secrets and code onto the new host

Keep decryption keys in memory only, and remove them when the runner exits:

```bash
<secret-reader> | ssh <host> 'umask 077; mkdir -p /dev/shm/restore; cat > /dev/shm/restore/key'
# first line of the runner on the host:
trap 'rm -rf /dev/shm/restore' EXIT
```

- If the existing restore script calls a secret manager or git host CLI that the new host lacks, put small
  stand-in scripts first in `PATH` that return the already delivered files. The tested script runs unchanged.
- Send code as a `git bundle` when the host has no repository access.
- If the backup holds several settings files, compare them by key name plus a short salted hash of each value.
  Never print values to find out which file is current.

Run long steps detached, so a dropped ssh connection does not kill them:

```bash
systemd-run --unit=restore-db --collect --property=Nice=10 \
  --property=StandardOutput=append:/var/log/restore-db.log \
  --property=StandardError=append:/var/log/restore-db.log /root/restore-db.sh
while systemctl is-active -q restore-db; do sleep 3; done; tail -5 /var/log/restore-db.log
```

`--collect` discards the unit when it ends, so have the script print an explicit success line and check for it.

## 3. Restore, and do not believe the first "healthy"

The official Postgres image starts a **temporary server** during first-run init, then restarts. A health check
over the local socket passes against the temporary one, and the restore dies partway through. The temporary
server does not listen on TCP, so require TCP:

```bash
until docker exec <db> pg_isready -h 127.0.0.1 -U <user> -q; do sleep 1; done
docker exec <db> psql -h 127.0.0.1 -U <user> -d <db_name> -Atc 'select 1'
```

Then prove the data by exact row count per table, on both sides:

```sql
select table_schema, table_name,
  (xpath('/row/c/text()', query_to_xml(
    format('select count(*) as c from %I.%I', table_schema, table_name), false, true, '')))[1]::text::bigint as n
from information_schema.tables
where table_type = 'BASE TABLE' and table_schema not in ('pg_catalog', 'information_schema')
order by 1, 2;
```

Explain every difference. Expiring sessions are a fine explanation once you have confirmed that is what the
rows are. Also decrypt one stored encrypted credential with the restored key: matching counts say nothing about
whether the encryption key is the right one.

## 4. Start dark and test privately

Bind to a private address, start with the holds from step 1, and put a throwaway proxy on the compose network
with a locally issued certificate. Test **every** hostname before touching DNS:

```bash
for h in $(cat hostnames.txt); do
  printf '%s ' "$h"
  curl -sk -o /dev/null -w '%{http_code}\n' --resolve "$h:443:<proxy container ip>" "https://$h/"
done
```

Then prove the hold worked with SQL, not by assumption: count rows created since start in each email, message
and webhook delivery table. The answer must be zero.

For customer hostnames, classify each one by whether the restored data holds a usable destination for it. A name
that fails here will fail in public, and it is cheaper to learn that now.

Restore certificates **and the ACME account key**, and test them here too. Reissuing everything on cutover day
risks rate limits.

## 5. Work out what the jobs would do when released

Read each job loop, then run its selection query read-only against the restored data. Write down the exact
list: which notices, to how many customers, which posts, which repairs.

- Check the dedup keys to see what was already sent before the outage.
- List payment events that were never delivered. Stripe example: `GET /v1/events?delivery_success=false&created[gte]=<outage start>`.
- Look for jobs that **repair infrastructure**. One that still expects the old server address will undo your
  cutover as soon as it runs. Update its expected address first.

Show this list to the owner. It is the decision they need to make.

## 6. If the host already runs something else

- Give your product its own address and its own ports. On clouds with reserved IPs, bind to the private address
  the provider maps the reserved IP to, not to the public one.
- If the neighbour publishes on all addresses, narrow it to its own address: copy its compose file, edit,
  `docker compose config -q`, then recreate only its web container with `--no-deps`.
- Poll it, and restore the old file automatically if it does not return 200 within the limit.
- Prove you left the rest alone by comparing container ID and start time before and after:

```bash
docker inspect -f '{{.Id}} {{.State.StartedAt}}' <neighbour-app>
```

## 7. Cut over with a canary

1. Back up the env file and proxy config. Save the current DNS answers for every name.
2. Hold payment webhooks at the proxy. A 5xx makes the provider keep the event and retry; a 200 loses it.

   ```
   handle /webhooks/<provider> {
     respond "temporarily held" 503
   }
   ```

3. Move one low-risk name, such as the status page. Check it from outside.
4. Move the rest. Have the DNS script take the **expected old value** and the new value, and refuse on mismatch.

Retries do not last forever. Check the provider's retry window and release this hold inside it.

## 8. Release holds one at a time

For each hold, with the owner's go-ahead for anything customers will see:

1. Back up the file and change exactly one line. Refuse if the line does not appear exactly once.
2. Recreate only the affected service: `docker compose up -d --no-deps <service>`.
3. Wait for healthy, then wait longer than the shortest job interval.
4. Read warnings and errors grouped by message, and count new outbound rows.
5. Compare with the list from step 5. Anything not on it means put the hold back.

After lifting the webhook hold, send an unsigned POST. The app should reject it with its own signature error. A
503 means the hold is still in place.

## 9. Prove the new backup before relaxing

A new server needs a new backup job, and a backup is unproven until restored. Download it from off site, decrypt,
`gzip -t`, restore into a throwaway container started with `--network none`, and compare counts using the query
in step 3. Then delete the unlocked key and the throwaway container.

## Pitfalls actually hit

- **Replacing a bind-mounted file does nothing.** An editor or `mv` creates a new inode and the container keeps
  the old one. Write in place (`cat new > file`), or recreate the container.
- **`ssh host bash -s` stops halfway.** An inner `docker exec -i` or `psql` reads the rest of the script as its
  input. Add `</dev/null` to it.
- **`sed -i` differs between macOS and Linux.** Use a short script that asserts one match.
- **Blaming the move for old faults.** Compare failure history first. An alert that was already failing before
  the outage is a separate bug.
- **Undo copies contain live secrets.** Keep them in a root-only directory and list them for later deletion.
- **CDN rules typed through a browser can lose characters.** Read the rule back before saving.

## Done means

- [ ] Per-table counts match the backup, with every difference explained
- [ ] A stored encrypted credential decrypts
- [ ] Every hostname answers from outside, with a valid certificate
- [ ] Every row of the hold table is released, or has an owner and a date
- [ ] What was sent after release matches the predicted list
- [ ] The co-resident service has the same container ID and start time
- [ ] The new off-site backup has been restored once
- [ ] Keys, throwaway containers and undo copies are removed or listed
