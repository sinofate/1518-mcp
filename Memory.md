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
- Smithery publishing first failed with `@sinofate/1518-divination` because namespace `@sinofate` did not exist. Created and switched to namespace `sinofate`, then published with `sinofate/1518-divination`.
- Smithery server page: `https://smithery.ai/servers/sinofate/1518-divination`.
- Smithery release accepted: `e9aec5ed-83eb-4ee4-8a95-d81327d942ad`, status initially `PENDING`.
- Smithery scan succeeded: server info `1518-divination / 1.44.28`, capabilities found `13 tools`; resources/list and prompts/list are unsupported by design.
- Smithery proxy connection verified: `smithery mcp add sinofate/1518-divination` returned `connected`, proxy URL `https://server.smithery.ai/sinofate/1518-divination`.
- Smithery tool listing verified through connection `1518-divination`: 13 tools returned.
