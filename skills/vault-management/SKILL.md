---
name: vault-management
description: Manage Obsidian vault notes, frontmatter, tags, and search. Use when the user asks to find, create, edit, tag, or organize notes in their Obsidian vault.
---

You have access to an Obsidian vault via the obsidian MCP server. Use these tools to interact with the vault.

## Available Tools

- **obsidian_read_note** — Read a note's content and metadata. Accepts path relative to vault root.
- **obsidian_update_note** — Modify a note via append, prepend, or overwrite.
- **obsidian_search_replace** — Find and replace text in a note. Supports regex.
- **obsidian_global_search** — Search across the entire vault with filtering and pagination.
- **obsidian_list_notes** — List files in a directory with optional name/extension filters.
- **obsidian_manage_frontmatter** — Get, set, or delete YAML frontmatter fields without touching note content. This is the preferred way to edit metadata.
- **obsidian_manage_tags** — Add, remove, or list tags (both frontmatter and inline).
- **obsidian_delete_note** — Permanently delete a file.

## Best Practices

### Frontmatter operations
Always use `obsidian_manage_frontmatter` instead of manually editing YAML blocks. It handles serialization correctly and won't corrupt existing content.

When adding frontmatter to multiple files (bulk operations), process them sequentially and report progress.

### Search
Use `obsidian_global_search` for vault-wide queries. It supports:
- Full-text search across all notes
- Filtering by path (folder)
- Filtering by tags
- Pagination for large result sets

For finding specific files by name, use `obsidian_list_notes` with a name filter — it's faster than full-text search.

### Writing notes
When creating new notes, always include frontmatter with at least:
- `created` date
- Relevant `tags` array
- Any type-specific fields (see vault conventions below)

When appending to notes, use `obsidian_update_note` with append mode — never read-modify-write the whole file.

### Vault conventions
Respect the user's existing folder structure and naming conventions. Before creating files, check what patterns exist in the target folder using `obsidian_list_notes`.

### Safety
- Never delete notes without explicit user confirmation
- When doing bulk operations, always preview the scope first (list affected files) before executing
- Back up frontmatter values before overwriting them in bulk operations
