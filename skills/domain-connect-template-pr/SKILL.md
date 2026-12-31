---
name: domain-connect-template-pr
description: Add or update a Domain Connect template in the public Domain-Connect/Templates repo so it passes review the first time. Covers comparing the live upstream file with yours, linting with dc-template-linter, producing the two signed test links the pull request checklist asks for (apex and subdomain) from the online editor, checking the signing key and logo, and opening a one-file pull request through the GitHub API without cloning. Use when the user says "update our Domain Connect template", "submit a template to Domain Connect", "our one-click DNS setup writes the wrong IP", "publish a provider template", or when a server move means a hard coded address in a published template is now wrong.
---

# Domain Connect Template Pull Request

A Domain Connect template is a public JSON file that tells DNS providers which records to write when
a customer clicks "connect". You do not control when providers pick up a change, so each mistake
costs a full review and rollout cycle. Get the evidence reviewers want before opening the pull request.

## 1. Compare with what is live

The live file is the truth, not your local copy. No clone needed:

```bash
F=<providerId>.<serviceId>.json
gh api repos/Domain-Connect/Templates/contents/$F --jq .content | base64 -d > live.json
diff <(jq -S . live.json) <(jq -S . "$F")
gh api repos/Domain-Connect/Templates/contents/.github/pull_request_template.md --jq .content | base64 -d
```

Read the checklist fresh each time, plus the body of one recently merged pull request.

## 2. Rules that reviewers check

- File name is exactly `<providerId>.<serviceId>.json`. Raise `version` on every change.
- `syncPubKeyDomain` is set. Do not combine it with `warnPhishing`.
- `syncRedirectDomain` is set if the flow uses `redirect_uri`.
- No SPF content inside a TXT record. Use the SPF record type.
- `txtConflictMatchingMode` is set on any TXT record that must be unique.
- No variable is the whole value of a record unless you justify it in the pull request.
- No bare variable as the whole `host`, no variable in `host` to build a subdomain, no explicit
  `%host%`. The caller passes the subdomain as the `host` parameter.
- `essential: "OnApply"` on records the customer may later change.

**Hard coded addresses go stale.** If a template contains your server's IP, a server move breaks every
new connection until the template is reviewed again. Prefer a variable with a `variableDescription`.
The cost: every apply request must now supply it, so ship the code that sends the variable before the
template goes live, and keep it harmless to send while the old version is still served.

## 3. Lint

```bash
dc-template-linter -tolerate warn "$F"
dc-template-linter -cloudflare "$F"
```

## 4. Make the test links

The checklist wants links from the online editor at
`https://domainconnect.paulonet.eu/dc/free/templateedit`. Run "Test apply template" twice:

| Run | Domain | Host |
|---|---|---|
| Apex | `example.com` | blank |
| Subdomain | `example.com` | `shop` |

Traps when an agent drives this page:

- **The editor is CodeMirror 6, not Ace.** `window.ace` is undefined. Pasting into the editor by hand
  always works. From a script, the view hangs off the `.cm-content` element (seen under `cmView` or
  `cmTile`, which are internals and can change).
- **The layout shifts after each run.** Screen coordinates go stale. Click by element reference.
- **The link carries a long encoded token.** Browser tools may refuse to return it because it looks
  like encoded data. Do not split or re-encode it to get around that filter. Use the page's own
  "Copy as Markdown link (GitHub)" button and read the clipboard.

Reading a clipboard can expose something private that was already there, so accept only the expected
shape and never print anything else:

```bash
pbpaste | python3 -c '
import re, sys
s = sys.stdin.read().strip()
ok = re.fullmatch(r"\[[^\]]*\]\(https://domainconnect\.paulonet\.eu/dc/free/templateedit\?token=[^)\s]+\)", s)
if not ok: sys.exit("clipboard does not hold the test link; not shown")
open(sys.argv[1], "w").write(s + "\n"); print("saved")
' link-apex.md
```

The copy button replaces whatever the user had on the clipboard. Tell them. The token contains the
template and the test inputs, so use only example values.

## 5. Check the evidence

- Each saved link returns 200 and its page shows the records you expect.
- `logoUrl` returns 200 with an image content type.
- The signing key is published: `dig +short TXT <key>.<syncPubKeyDomain>`, where `<key>` is the key
  name your apply links send. An empty answer means every signed request will fail.

## 6. Open the pull request without cloning

Cut the branch from the upstream head inside your fork. A stale fork then does not matter.

```bash
UP=Domain-Connect/Templates; FORK=<owner>/Templates; BR=<branch>
SHA=$(gh api repos/$UP/commits/master --jq .sha)
gh api repos/$FORK/git/refs -f ref=refs/heads/$BR -f sha=$SHA
OLD=$(gh api "repos/$FORK/contents/$F?ref=$BR" --jq .sha)      # omit for a new template
gh api -X PUT repos/$FORK/contents/$F -f branch=$BR -f sha=$OLD \
  -f message="Update <service> template" -f content="$(base64 < "$F" | tr -d '\n')"
gh api "repos/$UP/compare/master...<owner>:$BR" --jq '{ahead_by, behind_by, files: [.files[].filename]}'
```

Continue only if it says 1 ahead, 0 behind, and exactly one file. Then:

```bash
gh pr create -R $UP --base master --head <owner>:$BR --title "<title>" --body-file body.md
gh pr checks -R $UP <number>
```

Fill in every checklist line honestly, paste both links, and justify any exception in a sentence. This
publishes to a public repo under the user's account, so have their go-ahead first.

## Done means

- Both linter runs are clean, or each warning is explained in the body.
- Both links open and show the right records.
- The public checks pass.
- You reported "submitted, waiting for maintainers". Merged is a separate event, and each DNS provider
  adopting the new version is another one after that.
