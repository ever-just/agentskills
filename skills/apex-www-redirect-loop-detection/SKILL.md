---
name: apex-www-redirect-loop-detection
description: Detect when a bare domain and its www name redirect to each other forever, and tell the owner which redirect to turn off. Covers why the loop cannot be caught before DNS is written, how to classify a probe's hop chain into three answers (loops, does not loop, cannot tell), the lookalike hostname and missing certificate cases that cause false alarms, and recording a state change once. Use when the user reports "too many redirects" or ERR_TOO_MANY_REDIRECTS on a custom domain, when a product forwards the bare domain to www (or the reverse) for customers, or when adding domain health checks to a hosting, DNS or custom domain product.
---

# Apex and www Redirect Loop Detection

Two systems each hold half of the loop. Your edge or DNS host forwards `<domain>` to
`www.<domain>`. The customer's app has its own "primary domain" setting and redirects
`www.<domain>` back to `<domain>`. Each is correct alone. Together the visitor never arrives.

## Why a check before the write does not work

The app's redirect only shows once www reaches the app, which is after the records are live. Before
that there is nothing to observe. So this is a health check that runs after setup, not a validation
rule that refuses the setup.

## The probe

Request `https://www.<domain>/`, follow redirects with a small cap (10), and keep the hostname of every
hop, the final status, and which host failed, if one did.

- Run it only once the DNS records are confirmed in place. Before that it reports on the old host.
- Give the whole chain one time budget, for example 15 seconds.
- The hostnames come from customers and from redirects, so guard against SSRF: resolve through public
  resolvers and refuse private, loopback and link local addresses **at every hop**, not only the first.

## Three answers, not two

Evaluate in this order. `root` is the bare domain.

| # | What the probe saw | Answer |
|---|---|---|
| 1 | No status at all, or an answer over plain HTTP only | Cannot tell |
| 2 | No error and the final response is not a redirect | Does not loop |
| 3 | The host that failed is `root`, or any hop's hostname equals `root` | Loops |
| 4 | No error | Does not loop |
| 5 | An unrelated host failed | Cannot tell |

"Cannot tell" keeps the previous answer. It never clears an alarm and never raises one. The common
cause is an app that is still being issued its certificate, which is normal in the first minutes.

Rule 2 comes before rule 3 on purpose: one trip through the bare domain that ends on a page is not a
loop. A 403 or a 404 is also a page, not a loop.

Rule 3 counts `root` as a loop even when `root` itself fails to answer, because www is sending visitors
to the name that your side forwards back to www. This holds only where you know the bare domain is
forwarded to www. Without that, first confirm `root` redirects to www.

Compare hostnames exactly and without case. A substring or prefix match flags
`<domain>.example.net`, which is a different site.

## Reporting

- Store the state with the domain. Write one timeline entry when it starts and one when it ends, not
  one per check.
- Say what to do, in the owner's terms: "Your app sends www back to the bare domain. In your app's
  domain settings, make `www.<domain>` the primary domain, or turn off its redirect."
- Do not repair it automatically. Either side could be the one the owner wants to keep.

## Test cases worth having

| Case | Expected |
|---|---|
| www and root bounce until the cap | Loops |
| www redirects to root, root does not answer | Loops |
| www goes to another host, then to `ROOT` in upper case | Loops |
| www serves a page, or redirects to another path on www that does | Does not loop |
| www answers 403 | Does not loop |
| One trip through root, then a page | Does not loop |
| www redirects to `<domain>.example.net` and hits the cap there | Not blamed on root |
| www redirects to an unrelated host that is down | Cannot tell |
| No certificate on www yet | Cannot tell |
| No answer | Cannot tell |

Run each "cannot tell" case twice, once with a stored loop and once without, and assert that the stored
value did not change.

## Check one by hand

```bash
curl -sIL --max-redirs 10 --max-time 15 https://www.<domain>/ | grep -iE '^(HTTP|location)'
curl -sI --max-time 10 https://<domain>/ | grep -iE '^(HTTP|location)'
```

Alternating `location` lines between the two names confirm it. Browsers cache permanent redirects, so
retest in a private window after the fix.

## Limits

This was built and tested against simulated hop chains, not a live looping site. It misses domains that
are not monitored and the time before the first check. A site that redirects only some visitors (by
country, cookie or user agent) can loop for them and pass the probe.
