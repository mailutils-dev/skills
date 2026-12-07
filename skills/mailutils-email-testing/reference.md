# mailutils.dev reference

## MCP tools

Server: `https://api.mailutils.dev/mcp` (Streamable HTTP). Send
`Authorization: Bearer <api key>`.

| Tool | Key needed | What it does |
| --- | --- | --- |
| `get_project` | any | The project's email domain, an example address and SMTP sandbox settings |
| `new_address` | any | A unique `agent+<random tag>@…` address and its `created_at`. Optional `inbox` and `tag` |
| `list_messages` | read | Emails newest first, with `otp`, `initial_password` and `primary_link`; no bodies, no `warnings` |
| `wait_for_message` | read | Waits for a match and returns it: 30 s by default, `timeout_seconds` up to 60. `count` waits for several |
| `get_message` | read | One email by `id`: body as short markdown, `kind`, `warnings`, links, attachment names. `format: "text"` for the text as sent, `include_html` for the markup |
| `list_addresses` | read | Addresses that received email, with counts and the latest subject |
| `get_attachment` | read | One attachment: text files as text, images up to 1 MB as an image |
| `extract` | read | A regular expression (RE2) over the body, subject, HTML or links (`in`) |
| `mark_read` | full | Mark by `id` or filter as read, or unread with `read: false` |
| `delete_messages` | full | Delete by `id`, by filter, or `all: true` |
| `reply_to_message` | full | Reply to the sender. Paid plans, replies turned on, email from outside the SMTP sandbox, DKIM-signed sender, no warnings, at most 3 per email |

MCP filters for list, wait, mark and delete:
- `inbox`
- `tag`
- `to`: the exact address
- `query`: full-text search
- `since`: RFC 3339 or Unix ms; only email received after it

The server also offers two prompts, `test_email_flow` and `triage_inbox`, and
each email as a resource, `mailutils://messages/{id}`.

## HTTP API (when MCP isn't connected)

Base URL `https://api.mailutils.dev`, header `Authorization: Bearer <api key>`.

Query parameters:
- `inbox`
- `tag`
- `to`
- `q`: full-text search
- `unread=true`
- `since`
- `before`
- `limit`

To make an address yourself, call `GET /v1/project` for `domain`, then use
`agent+<short random tag>@<domain>`.

```sh
# Wait for the email to a test address (up to 60 s; 408 if nothing comes)
curl -s -H "Authorization: Bearer $MAILUTILS_API_KEY" \
  "https://api.mailutils.dev/v1/messages/wait?to=agent%2Babc123@<project>.mailutils.dev&timeout=30"
# → { "id": "…", "subject": "…", "otp": "123456", "primary_link": "https://…", … }

# The same email, cleaned up for an AI agent, with warnings
curl -s -H "Authorization: Bearer $MAILUTILS_API_KEY" \
  "https://api.mailutils.dev/v1/messages/<id>/readable"
```

| Endpoint | |
| --- | --- |
| `GET /v1/messages/wait` | Blocks until a match exists (max 60 s), returns the newest |
| `GET /v1/messages` | Summaries, newest first |
| `GET /v1/messages/{id}` | The full email: `text`, `html`, `otp`, `initial_password`, `links`, `primary_link` |
| `GET /v1/messages/{id}/readable` | Short markdown body, `kind`, `warnings`, and a `notice` that the content is the sender's |
| `GET /v1/project` | The project's domain and sandbox settings |

Full documentation: https://mailutils.dev/docs?utm_source=github&utm_medium=skill&utm_campaign=agent-skill
