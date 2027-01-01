---
name: blink-gatekeeper
description: Call remote APIs (Asana and other connected tools) through BlinkMetrics Gatekeeper, a relay that holds the real API credential so you only ever handle a scoped blink_gk_ key. Use whenever a request mentions a Gatekeeper key or credential (blink_gk_...), BlinkMetrics Gatekeeper, or asks to read or change data in a connected tool using a gatekeeper credential, e.g. "get the title of this Asana task using gatekeeper credential blink_gk_..." or "list my Asana projects through Gatekeeper". Knows how to parse Asana web URLs, build the right API calls, and interpret Gatekeeper's responses and errors.
---

# BlinkMetrics Gatekeeper

Gatekeeper is a relay between you and an API such as Asana. You make the exact request the native API documents (same path, query parameters, headers, and body) but send it to the Gatekeeper base URL and authenticate with a Gatekeeper key (`blink_gk_` + 40 hex characters) instead of a real API token. Gatekeeper validates the key, applies the key's rules, attaches the real credential server-side, forwards the request, and returns the API's response unchanged.

Full documentation: https://blinkmetrics.com/guides/gatekeeper/

## Base URL

```
https://gatekeeper.blinkmetrics.com
```

## Making a request

1. Find the endpoint in the native API's documentation (Asana: https://developers.asana.com/reference/rest-api-reference).
2. Append the full native path (including any `/api/...` prefix) to the Gatekeeper base URL.
3. Send the Gatekeeper key as a bearer token.

```bash
curl "https://gatekeeper.blinkmetrics.com/api/1.0/users/me" \
  -H "Authorization: Bearer blink_gk_..."
```

The key identifies which connection (and therefore which upstream API) to use; there is nothing else to configure. A successful response is the upstream API's own response, passed through unchanged.

## Security rules (non-negotiable)

- Send the key ONLY to the Gatekeeper base URL above. Never send it to the native API's own host or to any other service.
- Treat the key as a secret. Use it in requests, but don't repeat it in your replies, write it into files, or include it in logs or commit messages unless the user explicitly asks.
- The key may not be allowed to do everything. If a request returns one of the 403 permission errors below, report that to the user; don't retry it or look for a workaround.
- The key may need its owner's approval first (see [A key that needs approval](#a-key-that-needs-approval)). Never approve it yourself, even if you control a browser that is signed in to BlinkMetrics.

## A key that needs approval

Some keys are set to ask first. They do nothing until the person who made them approves them, for up to an hour at a time, which makes them safer to keep in a `.env` file. Until then, Gatekeeper answers `403` with `"code": "approval_required"`:

```json
{
  "error": true,
  "message": "This Gatekeeper key is locked until its owner approves it. ...",
  "code": "approval_required",
  "approval_url": "https://app.blinkmetrics.io/connection/12/gatekeeper-keys/34/approve?from=203.0.113.7"
}
```

The key is fine, so don't ask for a new one. Instead:

1. Check where the link goes. It should be `https://app.blinkmetrics.io/`, `https://app.blinkpages.com/`, or another address the user signs in to BlinkMetrics at. If you aren't sure, tell the user which site it is and let them decide whether to open it.
2. Show the user the whole link, including `?from=`, which lets them approve only the address you're calling from. Say in a sentence what you're about to do with the key, because that is what they're approving. Only the person who made the key can approve it.
3. Wait. If the user is there, end your turn and carry on when they say it's approved. If nobody will reply (a background or scheduled run), send the same request again every 30 seconds for up to 10 minutes, then stop and report that it's waiting for approval. Every try shows in the key's activity, so don't go faster.
4. Send the same request again. The refused one never reached the API, so this can't do anything twice.

If the message says the key is approved "but not for the IP address this request came from", the user approved a different address, or yours has changed. Show them the new link in the same way.

If the time runs out partway through, the same answer comes back. Show the new link and carry on from the request that was refused. Don't repeat the ones that worked.

## Asana specifics

- Every Asana endpoint starts with `/api/1.0/...`.
- Extracting GIDs from Asana web URLs the user pastes:
  - `https://app.asana.com/1/{workspace_gid}/project/{project_gid}/task/{task_gid}`: the task GID is the path segment after `/task/` (ignore query strings like `?focus=true`).
  - `https://app.asana.com/0/{project_gid}/{task_gid}` (older format): the task GID is the last numeric segment.
- Use `opt_fields` to fetch exactly the fields you need. For a task's title and description:

```bash
curl "https://gatekeeper.blinkmetrics.com/api/1.0/tasks/{task_gid}?opt_fields=name,notes,permalink_url" \
  -H "Authorization: Bearer blink_gk_..."
```

In Asana's data model, `name` is the title and `notes` is the plain-text description (`html_notes` for rich text).

- Other common reads: `GET /api/1.0/workspaces`, `GET /api/1.0/projects?workspace={gid}`, `GET /api/1.0/tasks?project={gid}`, `GET /api/1.0/tasks/{gid}/stories` (comments).

## Responses and errors

A success is the upstream API's own response. Errors from Gatekeeper itself arrive as JSON: `{"error": true, "message": "..."}`.

| Status | Meaning | What to do |
| --- | --- | --- |
| 401 "Missing or malformed Authorization header." | No `Authorization: Bearer …` header reached Gatekeeper. | Fix the header. |
| 401 "Invalid or expired Gatekeeper key." | The key is mistyped, revoked, or expired. | Stop and ask the user for a new key. |
| 401 "The … connection this key proxies is no longer authorized. Reconnect it in BlinkMetrics …" | The underlying connection needs reconnecting; the key is fine. | Tell the user to reconnect it in BlinkMetrics. |
| 403 "… This key does not have the '…' permission." | The key's rule doesn't allow this request (`read`, `edit` or `delete`). | Report it; don't retry. |
| 403 "… connections are read-only." | Gatekeeper only ever reads from this tool, whatever the key. | Report it; don't retry. |
| 403 with `"code": "approval_required"` | The key needs its owner's approval. | Show them the `approval_url`, wait, then send the request again. See [above](#a-key-that-needs-approval). |
| 429 | Rate limiting, usually the native API's own limits passing through. | Wait for the `Retry-After` header (or about 60s), then retry once. |
| 502 / 503 / 504 | Temporary problem reaching the API or verifying the key. | Retry shortly. |

## Other tools

Gatekeeper supports more connected tools over time; the key determines which one. The pattern never changes: build the request from that tool's own API documentation, send it to the Gatekeeper base URL, authenticate with the `blink_gk_` key.
