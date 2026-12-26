# Ready MCP configurations

Drop one of these files into your client and the Actors appear as tools. Replace `<YOUR_APIFY_TOKEN>` with a token from https://console.apify.com/settings/integrations (free account is enough; all 26 Actors are free to run at the moment, you pay only Apify compute).

| File | Tools | Clients |
|---|---|---|
| all-26.json | all 26 Actors + Apify Store search + docs | Claude Desktop, Claude Code, Cursor, Windsurf (`mcpServers` format) |
| all-26.vscode.json | same | VS Code / GitHub Copilot (`servers` format, asks for the token) |
| sales-and-research.json | contacts, email validation, domains, jobs, news, company report, shops, app reviews, screenshots, affiliate links | `mcpServers` |
| public-data.json | Grants.gov, ClinicalTrials.gov, CMS Open Payments, ORCID, Internet Archive, books, Dev.to | `mcpServers` |
| developer-ecosystems.json | Hugging Face, npm/PyPI, VS Code, Firefox, Edge, Artifact Hub, Atlassian | `mcpServers` |
| `<actor-name>.json` | one Actor only | `mcpServers` |

Where to put it: Claude Desktop → claude_desktop_config.json; Claude Code → `claude mcp add --transport http apify "<url>" --header "Authorization: Bearer <token>"` or .mcp.json; Cursor → .cursor/mcp.json; VS Code → .vscode/mcp.json. Tool names arrive as `best_celerytop--<actor>`; each tool's description and input schema come straight from the Actor's Store page. Rate limit on mcp.apify.com: 20 requests per second per account. Details: [MCP page](../mcp/).
