# Muninn adapter

How the dream roles map onto a [Muninn](https://github.com/progamesigner/muninn) vault. Every Muninn call carries the profile's scope keys (`agent`, `user`).

**Store bootstrap:** before Step 0, call `load_session_context` with `include_layout: true`. Its memory layout and vault conventions define every path (root files, folders, channels, archive and retire formats) as well as limits, frontmatter, tool quirks and language. This adapter names no paths. Where this skill or adapter disagrees with them, they win. If the bootstrap fails or returns no layout, stop; do not guess paths.

## Roles

| Role | Where | Write with |
|---|---|---|
| journal | the layout's server-managed diary | `append_diary_entry` only |
| durable notes | the folders the conventions list for knowledge, work data and projects, shared channels included | `edit_memory_note`, `write_memory_note(s)` |
| feedback notes | the conventions' feedback folder | same |
| indexes | the layout's `MEMORY.md` and every `INDEX.md` the conventions require | same |
| core files | the layout's root files | `edit_memory_note` |
| archive | the conventions' archive path | `write_memory_note(s)` |

- **Default entrypoints:** the layout's `MEMORY.md` and every `INDEX.md` it links.
- **Archive `<area>`:** as the conventions define it; otherwise the source note's top folder, or `misc`.
- **Notes modified since a date:** `recall_memory_notes` with `modified_after`. It uses file mtime, so a restored or migrated note can look newer or older than it is.
- **Dream title:** `Muninn dream`. The profile may list older titles to search.
- **Report** `MEMORY.md`'s line count against the layout's cap.
