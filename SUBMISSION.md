# Registry Submission Notes

## Smithery

Official publishing route:

1. Open `https://smithery.ai/new`.
2. Choose URL / hosted server publishing.
3. Enter `https://www.1518.com/api/mcp`.
4. Complete the publishing flow.

Requirements matched by 1518:

- Public HTTPS URL: yes.
- Streamable HTTP transport: yes.
- Authentication: none.

CLI command once a Smithery API key is available:

```bash
SMITHERY_API_KEY=... npx -y smithery mcp publish "https://www.1518.com/api/mcp" -n "@sinofate/1518-divination"
```

Current status: attempted on 2026-07-03; blocked by missing Smithery API key.

## mcp.so

Submission target:

- Server name: `1518-divination`
- Title: `1518 Chinese Metaphysics MCP`
- Endpoint: `https://www.1518.com/api/mcp`
- Transport: `Streamable HTTP`
- Authentication: `none`
- Docs: `https://www.1518.com/en/mcp`
- Manifest: `https://www.1518.com/.well-known/mcp.json`
- Repository: `https://github.com/sinofate/1518-mcp`

Short description:

```text
Deterministic, free, no-auth MCP tools for Chinese naming and metaphysics: Chinese name analysis, BaZi / Four Pillars, compatibility, natal astrology, Qi Men Dun Jia, Feng Shui, date selection, Chinese almanac, number numerology, dream lookup, Chinese zodiac, and Western zodiac. Paid narrative reports are not exposed through MCP.
```

Current status: submitted via `chatmcp/mcpso` public GitHub issue:

```text
https://github.com/chatmcp/mcpso/issues/2985
```

## GitHub Topics

Recommended topics:

- `mcp`
- `model-context-protocol`
- `chinese-metaphysics`
- `bazi`
- `four-pillars`
- `chinese-name`
- `naming`
- `i-ching`
- `feng-shui`
- `divination`
