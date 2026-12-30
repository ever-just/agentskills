---
name: mcp-server-as-oauth-client
description: Connect your product to a vendor that has no self-serve OAuth app programme by becoming an ordinary OAuth client of the vendor's own hosted MCP server, then calling its tools from backend code with no LLM involved. Covers discovery, dynamic client registration, PKCE, the resource parameter, a tool allow list, truncated tool answers that look like missing data, token refresh and revocation, and a live test with a real negative control. Use when a vendor offers only API keys or a partner application form but ships an MCP server, when the user asks "can customers just sign in instead of pasting a key", "does their MCP server have OAuth", or when debugging an MCP client whose sign-in works but whose results are incomplete. For publishing your own MCP server use mcp-server-discoverability instead.
---

# A Vendor's MCP Server as Your OAuth Sign-In

## The problem

Customers should connect their vendor account by signing in. The vendor has no public OAuth app registration, only API keys or a partner form with a long wait. But the vendor has shipped a hosted MCP server for AI assistants, and such servers commonly support OAuth with dynamic client registration. Your backend can register, send the customer through the vendor's real sign-in, and call the MCP tools as a plain API.

## Decide first

| Question | If the answer is bad |
|---|---|
| Do the vendor's terms allow a product, not only an assistant, to use this server? | Ask the vendor in writing, or stop |
| Is there a normal OAuth programme or a scoped token page? | Prefer it. It is more stable and usually narrower |
| Do the tools cover every read and write you need? | Stop, or pair with another route for the gap |
| How broad is the scope? | Often the whole account. Tell the customer before they leave your page |
| Can you revoke? | If there is no revocation endpoint, say tokens expire on their own and do not claim they were revoked |

Ship it behind a switch that is off until the live test below passes.

## Steps

### 1. Discover

```bash
MCP=https://<mcp-host>/<path>
curl -s https://<mcp-host>/.well-known/oauth-protected-resource/<path>   # path-aware form first
curl -s https://<mcp-host>/.well-known/oauth-protected-resource          # then the root form
curl -si -X POST "$MCP" | grep -i www-authenticate                      # then the 401 hint
curl -s https://<auth-host>/.well-known/oauth-authorization-server
```

Need to see: `registration_endpoint`, `authorization_endpoint`, `token_endpoint`, `S256` in `code_challenge_methods_supported`. Note `scopes_supported`, `revocation_endpoint` and `token_endpoint_auth_methods_supported`.

Validate, because these documents decide where a customer's credentials go:

- Every endpoint is public https on a domain you expect for that vendor.
- `issuer` matches where you fetched it. Real vendors do break this. If one does, pin that single exact value in code for that vendor. Never loosen the check for everyone.

### 2. Register once, then reuse

Registration creates something at the vendor, so do it once per issuer and redirect URI, store the client, and guard it with a lock so two servers do not both register. Ask for `authorization_code` and `refresh_token`. Prefer a public client (`none`) where allowed. If the server insists on a secret, store it encrypted. On `invalid_client`, drop the stored client and register again.

### 3. Send the customer to sign in

Include `client_id`, `redirect_uri`, a signed single-use `state`, the PKCE `S256` challenge, scopes, and `resource` set to the exact value the metadata declared, trailing slash included. Add `offline_access` only if you will keep the connection. On return, check `state`, and `iss` when the server sends it.

### 4. Call tools like an API

`initialize`, then `notifications/initialized`, then `tools/call`, over streamable HTTP. Repeat the session id and protocol version headers. Accept both JSON and event-stream answers. Set a time limit and a size limit.

Keep a **narrow allow list in your own code**: these tools, these methods, this resource. The token may open the whole account, so the limit has to be yours. This matters most when the server has a generic "call any API" tool.

### 5. Read answers with suspicion

MCP answers are shaped for a language model, not for a program.

- **Truncation.** Long answers may be cut and marked, for example with a `truncated` flag or a word inside the text. A cut list looks exactly like missing records, and code that writes what is "missing" will then do damage. Treat truncated as an error, never as absence.
- **Errors inside success.** A refused call can arrive as HTTP 200 with `isError: true` and the vendor's real status inside a text block. Parse it.
- **Read the source.** If the vendor publishes the server as a package, read how it wraps and shortens answers. That is faster than guessing from samples. Reading is enough, so do not run it.
- **Cannot list.** Some sign-ins cannot list the customer's resources. Return an explicit "cannot list" and ask for the name. Do not return an empty list, which reads as "you have none".

### 6. Refresh and revoke

- Refresh one at a time per connection, and save the new pair before using it. With rotating refresh tokens, two parallel refreshes can end the connection.
- For one-time use, revoke when finished and confirm it by making a call that should now fail.

## Live test

1. **Negative control first.** Being redirected to the vendor's login page does not prove your client is accepted. Repeat with a made-up `client_id`. If the fake one gets the same redirect, that check proves nothing, and only a completed sign-in counts.
2. Sign in with a real account you own. Use one long wait for the person, then pause and ask for the resource name.
3. Read, write one harmless record, read it back, remove it, and read again.
4. Revoke, then confirm the token is refused.

Record what each run really proved. An account with no resources proves sign-in and revocation. It says nothing about reads or writes.

## Pitfalls

- A test harness that lists resources first will fail on vendors whose sign-in cannot list, and the failure looks like a bad token.
- Tool names and schemas can change without notice. Check `tools/list` for the ones you need and fail with a clear message.
- Never log the token, code, verifier or client secret, including inside error text.
- Keep the API key route. This one depends on a server the vendor built for something else.

## Combining with other skills

- `mcp-server-discoverability`: the other side, publishing your own server.
- `reversible-third-party-writes`: once signed in, how to change customer records safely.
