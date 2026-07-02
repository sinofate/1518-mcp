# 1518 MCP Distribution Memory

## 2026-07-03 Initial Public Distribution Anchor

- Purpose: make the hosted 1518 MCP server discoverable in the English agent ecosystem through GitHub, Smithery, and mcp.so.
- Canonical MCP endpoint: `https://www.1518.com/api/mcp`.
- Canonical discovery manifest: `https://www.1518.com/.well-known/mcp.json`.
- Docs: `https://www.1518.com/en/mcp`.
- Scope: documentation and registry metadata only; no private 1518 application source is included.
- Current server version at creation: `1.44.28`.
- GitHub public anchor repo created and pushed: `https://github.com/sinofate/1518-mcp`.
- GitHub topics set: `mcp`, `model-context-protocol`, `chinese-metaphysics`, `bazi`, `four-pillars`, `chinese-name`, `naming`, `i-ching`, `feng-shui`, `divination`.
- Remote endpoint smoke passed: `tools/list` returned 13 tools.
- mcp.so submission created via public GitHub issue: `https://github.com/chatmcp/mcpso/issues/2985`.
- Smithery CLI publishing attempted with `npx -y smithery mcp publish "https://www.1518.com/api/mcp" -n "@sinofate/1518-divination"`; blocked because Smithery requires an API key from `https://smithery.ai/account/api-keys`. No `SMITHERY_API_KEY` is present in the environment.
