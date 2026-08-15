# Instalação rápida

Sanções União Europeia é um servidor MCP remoto hospedado em `https://api.mcp.ai/p_sancoes_ue`. Você não baixa nem roda nada localmente — só aponta seu cliente pra essa URL.

A auth acontece em runtime: clientes com **OAuth 2.1** (Claude Desktop, Cursor, VS Code recentes) abrem o browser na 1ª chamada (magic-link). Clientes sem OAuth recebem a tool `authenticate` — abra `https://app.mcp.ai/agent-auth`, faça login, copie o JWT e cole no chat.

---

## Claude (Web e Desktop)

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → `Sanções União Europeia` / `https://api.mcp.ai/p_sancoes_ue`.

Config file (legado): `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) ou `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{ "mcpServers": { "sancoes_ue": { "type": "http", "url": "https://api.mcp.ai/p_sancoes_ue" } } }
```

## Cursor

[➕ Instalar no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=sancoes_ue&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9zYW5jb2VzX3VlIn0=)

`.cursor/mcp.json`:
```json
{ "mcpServers": { "sancoes_ue": { "url": "https://api.mcp.ai/p_sancoes_ue" } } }
```

## VS Code (Copilot Chat)

[➕ Instalar no VS Code](vscode:mcp/install?name=sancoes_ue&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_sancoes_ue%22%7D)

`.vscode/mcp.json`:
```json
{ "servers": { "sancoes_ue": { "type": "http", "url": "https://api.mcp.ai/p_sancoes_ue" } } }
```

## Outros clientes MCP

Qualquer cliente com **MCP over HTTP**. URL fixa:

```
https://api.mcp.ai/p_sancoes_ue
```

Dúvidas? [sancoes_ue@mcp.ai](mailto:sancoes_ue@mcp.ai)
