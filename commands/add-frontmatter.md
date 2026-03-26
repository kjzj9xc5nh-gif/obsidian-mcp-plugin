---
name: add-frontmatter
description: Add or update frontmatter fields across one or more Obsidian vault notes. Use for bulk metadata operations.
---

Add or update YAML frontmatter fields in Obsidian notes.

1. Identify target files — either specific paths or a folder + filter pattern
2. Use `obsidian_list_notes` to enumerate target files
3. Preview the operation scope: show how many files will be affected and what fields will be set
4. Get user confirmation before proceeding
5. Use `obsidian_manage_frontmatter` on each file (set mode)
6. Report results: files updated, any errors
