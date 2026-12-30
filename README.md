# Upwork MCP Connector for Muse

Connects Muse to Upwork through Upwork's official hosted MCP server (`https://mcp.upwork.com/mcp`) using OAuth 2.1 dynamic client registration. No password, API key or cookie is stored in this repo.

## What it does
- List Upwork accounts and freelancer dashboard
- Search jobs, read proposals, messages, offers and contracts
- Draft/submit proposals and send messages only after explicit confirmation

## Usage
```bash
python3 client.py list-tools
python3 client.py call-tool --name upwork__list_accounts --arguments-file args.json
```

Verified 2026-12-30: `list_accounts` and `get_freelancer_dashboard` returned live account data.

Official Upwork MCP docs: https://www.upwork.com/ai/mcp
