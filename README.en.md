# Sanções União Europeia

### Sanções União Europeia for Claude, ChatGPT and AI agents

Checks whether a name is on the European Union's financial sanctions list, for compliance and AML due diligence. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `Sanções União Europeia`, URL `https://api.mcp.ai/p_sancoes_ue`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=sancoes_ue&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9zYW5jb2VzX3VlIn0=)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=sancoes_ue&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_sancoes_ue%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_sancoes_ue
```

---

## 1 tool

| Tool | Description |
|---|---|
| `sancoes_ue_consultar` | Verifica se um nome consta na lista de sanções financeiras da União Europeia, para diligência de compliance e AML. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_sancoes_ue` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
