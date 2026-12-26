---
name: small-mac-agent-resource-guard
description: Keep a small Mac (8 GB memory, a few hundred GB of disk) alive while Claude Code runs long multi-agent coding work: diagnose why the machine keeps rebooting or freezing (Jetsam memory kills, shutdown causes), cap the Docker VM, size agent fan-out to the memory that is really free, and reclaim disk safely between batches (build caches, merged worktrees, Docker VM trim). Use when the Mac crashed or rebooted while agents or a workflow were running, when "resume" keeps crashing at the same spot, when free disk falls under what a build or release check needs, or before launching several building agents at once on a laptop.
---

# Small Mac agent resource guard

## The problem

A workflow that runs 6 or 7 coding agents in parallel, each compiling and
running tests, will exhaust an 8 GB Mac, especially when a Docker VM
(Colima, Docker Desktop, OrbStack) has already reserved most of the memory.
macOS does not show an error: it kills processes, then freezes or reboots.
Every "resume" relaunches the same parallel wave and crashes at the same point,
so the work looks cursed rather than oversized. In one real run the Mac
rebooted three times in one afternoon, and the second half of each task was
started four times without finishing.

Disk is the second failure: per-agent git worktrees, the Go build cache and
the Docker VM image grow by tens of GB over a day of agent work, and a
release check that needs about 30 GB free fails or stalls.

## 1. Diagnose a crash or reboot

```bash
last reboot | head -4                                   # when it went down
pmset -g log | grep -iE 'shutdown cause|previous shutdown' | tail -4
ls -lt /Library/Logs/DiagnosticReports | head            # JetsamEvent-*.ips = memory kill; *panic* = kernel panic
grep -o '"largestProcess" : "[^"]*"' /Library/Logs/DiagnosticReports/JetsamEvent-<date>.ips
sysctl -n hw.memsize; vm_stat | head -6; sysctl -n vm.swapusage; memory_pressure | tail -1
ps -Ao pid,rss,comm | grep -iE 'docker|colima|lima|orb|Virtualization' | grep -v grep
grep -E '^(cpu|memory|disk):' ~/.colima/default/colima.yaml
```

Reading it: a JetsamEvent at the crash time plus a VM holding most of RAM
means oversubscription, not faulty hardware. Then check which agents or
workflow wave were running at that minute (workflow journals, session logs).
If the same wave was relaunched on each resume, that is the cause.

## 2. Size the work to the machine

| Free memory with the VM running | Building agents at once |
|---|---|
| under 1 GB | 1, with the Docker VM stopped |
| 1 to 3 GB | 1 to 2 |
| 3 GB or more | 2 to 4 |

- Stop the VM while agents only write code: `colima stop` (frees its whole
  reservation). Start it only for steps that need containers, with a cap:
  `colima start --memory 3 --cpu 4`, and stop it after.
- Run workflow slices **sequentially** instead of one parallel wave. It is
  slower and it finishes. Plan the timeline honestly (one real plan went from
  "tonight" to "about a day and a half").
- Tell agents to run targeted tests with low parallelism (for example 2 test
  workers), and leave the full browser suite and full site build to the final
  release check.
- Check `memory_pressure | tail -1` and swap before each new batch, not after.
- Save the limit as a standing rule (project memory or CLAUDE.md) so later
  sessions do not fan out on this machine again.

## 3. Reclaim disk safely between batches

Trust `df -h /`, not `du`. On APFS, `du` over `/private/var/folders` or cloned
worktrees can report more than the disk size (one run showed 488 GB "used" on a
228 GB disk) because clones and shared blocks are counted repeatedly.

Rebuildable caches (no data loss):

```bash
go clean -cache                       # often 10 GB or more; rebuilt on demand
rm -rf ~/Library/Caches/staticcheck
# while a Go build is RUNNING, do not wipe the cache under it; delete only older entries:
find ~/Library/Caches/go-build -type f -name '*-[ad]' -mmin +1 -delete
colima ssh -- sudo fstrim -av         # hands freed space inside the VM back to macOS
```

Finished agent worktrees: remove one only when it has nothing unique.

```bash
w=<repo>/.claude/worktrees/<name>
dirty=$(git -C "$w" status --porcelain | wc -l)
unpushed=$(git -C "$w" log --oneline @{u}.. 2>/dev/null | wc -l)
[ "$dirty" -eq 0 ] && [ "$unpushed" -eq 0 ] && git worktree remove "$w"
git worktree prune
```

If a worktree is locked, check that the owning process is gone
(`ps -p <pid>`) before `git worktree unlock` and remove. Never `--force`
remove a worktree with uncommitted or unpushed work; push it first.

Make this a step between batches, not a rescue: in the real run disk fell to
1.9 GB, then 145 MB during a build, before cleanup became routine.

## Pitfalls actually hit

- Resuming a crashed parallel workflow as is: it crashes again at the same step.
- Docker VM sized at 6 of 8 GB "because it was the default" from an earlier setup.
- Wiping the whole Go build cache while a build was using it.
- Believing `du` totals over APFS directories.
- Freed space inside the Docker VM is not returned to macOS until `fstrim`.

## Verify

- `memory_pressure` reports normal and swap stays low through a full batch.
- `df -h /` shows the headroom the next step needs (for example 30 GB for a release check) before it starts.
- No new JetsamEvent reports and no unexpected entries in `last reboot` after the change.
