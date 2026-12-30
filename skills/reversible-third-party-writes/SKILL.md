---
name: reversible-third-party-writes
description: Replace or delete records in a system the customer owns (DNS zones, CRM fields, webhooks, calendar or commerce settings) so that any failure puts back exactly what was there. Covers deciding which old records truly clash, saving them before deleting, replacing only on the first write, restoring every name the write touched, and proving the restore on a live throwaway resource. DNS root domains are the worked example, including why a leftover AAAA breaks a site whose A record is right. Use when an integration must overwrite customer records, when the user says "remove the old records for them", "root domain will not connect", "undo what we changed", "put it back if it fails", or when reviewing any code that deletes customer data through a vendor API that has no transactions.
---

# Reversible Third-Party Writes

## The problem

Your integration has to write into a system the customer owns, and something old is in the way. If you leave it, the feature does not work. If you delete it and the next call fails, you have broken something that worked before you arrived. Vendor APIs rarely offer transactions, so you have to build the undo yourself.

The write path is easy. The bugs live in the restore path, because it only runs on a bad day.

## Rules

### 1. Delete only what cannot coexist

Write down the clash table before writing code. Everything not in the table is untouchable.

For DNS, at the exact name being written:

| Writing | Remove before the write | Remove after the write succeeds | Never touch |
|---|---|---|---|
| CNAME, ALIAS or ANAME | A, AAAA, and the other pointer types | nothing | MX, TXT, CAA, NS |
| A | CNAME, ALIAS, ANAME | AAAA, only if your service has no IPv6 address | MX, TXT, CAA, NS |

- "Before" means the vendor will refuse your write while the old record exists.
- "After" means both can exist, so keep the old one until yours has landed. A leftover AAAA is the classic silent failure: the A record looks right, yet IPv6 visitors still reach the old site.
- Check how the vendor already behaves. Some clear clashing types themselves, and doing it twice causes errors.

### 2. Save first, or do not delete

1. Read the live values now. Do not reuse values cached from an earlier attempt to decide what to delete.
2. Write them to durable storage (a ledger row, not process memory).
3. If the read fails or the durable save is switched off, refuse to replace. Fall back to telling the customer what to remove.

Save the whole record: every value in a multi-value set, the TTL, and vendor-specific attributes such as a proxy flag. A restore that brings back the address with the proxy turned off has changed how the site is served.

### 3. Replace only on the first write

A second apply (the customer signs in again, pastes a key again, or a repair job runs) must not delete. Once your record stands at a name, a different record beside it is one the customer added since.

Make the permission explicit: the caller marks the operation as a first write and passes the names you already wrote, which are skipped. Do not infer it from "a clash exists".

### 4. On failure, restore every name in the write

The tempting version restores only the names where something was deleted. It misses this case:

1. The write covers `<domain>` and `www.<domain>`.
2. `<domain>` had an A record. Yours is also an A, so nothing was deleted. It was overwritten.
3. The `www` write fails.
4. The restore sees no deletions and leaves `<domain>` pointing at you.

So for each name in the write:

| Before the write | Restore action |
|---|---|
| Same type existed | Write the old set back, whole |
| A clashing type existed | Remove yours, then write the old set back |
| Nothing of that type existed | Delete yours, if it landed |

Only delete in the last case. Many APIs replace a whole set, so writing the old set back already removes yours, and an extra delete can take out the value you just restored.

### 5. The restore must outlive the caller

- Run it on a context detached from the request, with its own time limit. A customer closing the tab may be the very thing that ended the write.
- Carry the saved originals across retries. On the second attempt the live value may be your own, and saving that as "the original" loses the real one.
- Use the same table for a later disconnect. Teach it every type the replace step can remove, including vendor-only types such as ALIAS and ANAME.

### 6. Say only what happened

"Your old records were put back" may appear only when the restore calls succeeded. If the restore failed, say so and list the old values so a person can re-enter them.

## Live proof

Unit tests with a fake vendor are necessary and not enough.

1. Use a throwaway resource you own. **Record its full state first.**
2. Look for state the API cannot recreate, such as a registrar parking page or a default landing record. If you find any, use another resource or accept the loss knowingly. In the run behind this skill, a test removed a parking entry that could not be put back.
3. Seed an old record that clashes. Run the real connect and confirm yours is live.
4. Disconnect, or force a failure on the second name. Confirm the old state returned, attributes included.
5. Read the result from the vendor API first, then from the authoritative name servers. Public resolvers lag, so a stale answer there is not a failed restore.
6. Change the restore code? Run the live loop again. Earlier proof does not carry over.

## Tests that earn their keep

- [ ] Each new test fails on the old code. Revert the fix, watch it go red, put it back.
- [ ] First name succeeds as a same-type overwrite, second name fails: first name is restored.
- [ ] Caller cancels mid-write: restore still runs.
- [ ] Second apply with a customer-added record beside yours: it stays.
- [ ] Durable save off, or live read fails: nothing is deleted.
- [ ] Multi-value set returns with all its values.
- [ ] MX, TXT, CAA and NS are identical before and after.
- [ ] The fake vendor is strict. One that accepted a subdomain as its own zone let a write to the wrong place pass.

Then get an independent review of the delete and restore code alone, giving the reviewer the diff and not your conclusions. In the source run the suites were green and a review still found six points: four were fixed and two documented.

## Pitfalls

- **Forwarding loops.** If you forward the bare domain to `www` and the origin redirects `www` to the bare domain, visitors go round forever. Check the origin's redirect before enabling a forward.
- **CAA reach.** A CAA record at the root also governs names below it that have none of their own. Adding one for the root can block certificates for `www`.
- **Trusting an old log.** Check the timestamp of a test log before reading it as this run's result.
- **Offering no way out.** When replacing is not safe, show the exact records to remove. A refusal with no next step is a dead end.

## Combining with other skills

- `custom-domain-email-dns-diagnosis`: find out who is authoritative for the zone before writing to it.
- `production-revert-discipline`: the same idea applied to your own deployments.
- `tdd`: for the red then green step on each restore case.
