# obsidian-vault

A Claude Code / Cowork plugin that connects Claude to your Obsidian vault via the [Local REST API](https://github.com/coddingtonbear/obsidian-local-rest-api) plugin.

## What it does

- Read, create, update, and delete notes
- Search your vault (full-text and by path/tag)
- Manage YAML frontmatter fields without touching note content
- Add, remove, and query tags (frontmatter and inline)
- Bulk operations with safety previews

## Prerequisites

1. [Obsidian](https://obsidian.md) with the **Local REST API** community plugin installed and enabled
2. Node.js v18+
3. The Local REST API plugin's HTTP server enabled (Settings > Local REST API > Enable Non-encrypted HTTP Server)

## Installation

### Claude Code CLI

```bash
claude plugin install obsidian-vault@hollowaze
```

### From source

```bash
claude --plugin-dir /path/to/obsidian-mcp-plugin
```

On first run, you'll be prompted for:
- **obsidian_api_key** — your API key from the Local REST API plugin settings

The server connects to `http://127.0.0.1:27123` by default (the Local REST API default port).

## Plugin structure

```
obsidian-mcp-plugin/
├── .claude-plugin/
│   └── plugin.json          # manifest + userConfig
├── .mcp.json                # MCP server config (obsidian-mcp-server)
├── package.json             # npm dependencies
├── hooks/
│   └── hooks.json           # SessionStart hook for npm install
├── skills/
│   └── vault-management/
│       └── SKILL.md         # Vault operation best practices
├── commands/
│   ├── vault-search.md      # /vault-search command
│   └── add-frontmatter.md   # /add-frontmatter command
└── README.md
```

## How it works

The plugin bundles [obsidian-mcp-server](https://github.com/cyanheads/obsidian-mcp-server) (cyanheads) as an npm dependency. A `SessionStart` hook auto-installs dependencies on first run and when `package.json` changes. The MCP server connects to Obsidian's Local REST API on localhost.

**Requires Obsidian to be running** — the REST API plugin only serves requests while Obsidian is open.

## Available tools (via MCP)

| Tool | Description |
|------|-------------|
| `obsidian_read_note` | Read note content and metadata |
| `obsidian_update_note` | Append, prepend, or overwrite notes |
| `obsidian_search_replace` | Find/replace with regex support |
| `obsidian_global_search` | Vault-wide search with filters |
| `obsidian_list_notes` | Directory listing with filters |
| `obsidian_manage_frontmatter` | Get/set/delete YAML fields |
| `obsidian_manage_tags` | Tag operations (frontmatter + inline) |
| `obsidian_delete_note` | Delete files |

## License

MIT
