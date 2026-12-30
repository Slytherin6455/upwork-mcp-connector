# Upwork

- `custom.upwork` connects Muse to Upwork through the official hosted MCP server at `https://mcp.upwork.com/mcp`. It authenticates with OAuth 2.1 dynamic client registration and calls only `mcp.upwork.com`.

- Helper: `python3 ~/workspace/custom-connectors/custom.upwork/bin/client.py list-tools` and `call-tool --name <tool> --arguments-file <json>`.

## Connect

```json
{"provider":"upwork","auth_scheme":"oauth2_code","issuer_domain":"upwork.com","authorization_url":"https://www.upwork.com/ab/account-security/oauth2/authorize","token_url":"https://www.upwork.com/api/v3/oauth2/token","token_endpoint_auth_method":"none","resource":"https://mcp.upwork.com/mcp","revoke_url":"https://www.upwork.com/api/v3/oauth2/token/revoke","registration_url":"https://www.upwork.com/register","api_hosts":["mcp.upwork.com"]}
```

## Verified operations

- `upwork__list_accounts` with `{}` returned the freelancer account and `org_uid` on 2026-12-30.

- `upwork__get_freelancer_dashboard` with `{"action":"check","org_uid":"<org_uid>","params":{}}` returned Connects balance, invitations, contracts and matching jobs on 2026-12-30.

- Allowed tools are listed in `ALLOWED_TOOLS` in the helper. Read tools first. Proposal, message and offer writes require explicit user confirmation and preview confirmation where the tool returns one.

## Limits

- Financial actions complete on upwork.com. Connects are spent only on confirmed proposal submission. Respect Upwork MCP rate limits and terms. Never retry a timed-out write without reading current state first.
