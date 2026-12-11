# Muninn adapter

How the dream roles map onto a [Muninn](https://github.com/progamesigner/muninn) vault. Every Muninn call carries the profile's scope keys (`agent`, `user`).

**Store bootstrap:** before Step 0, call `load_session_context` with `include_layout: true`. Its layout and vault conventions are the source for paths, limits, frontmatter, archive and retire formats, tool quirks and language. Where this skill or adapter disagrees with them, they win.

## Roles

| Role | Where |
|---|---|
| journal | `Agents/diary/` |
| durable notes | `Agents/projects/`, `Agents/topics/`, `Agents/workspaces/` |
| feedback notes | `Agents/feedback/` |
| indexes | `Agents/MEMORY.md` and every `INDEX.md` |
| core files | the layout's root files |
| archive | the conventions' `archives/` path |

- **Default entrypoints:** `Agents/MEMORY.md` and every `INDEX.md` it links.
- **Archive `<area>`:** the source's folder under `topics/`, or `projects/<group>`, or `workspaces`, or `misc`.
- **Notes modified since a date:** `recall_memory_notes` with `modified_after`. It uses file mtime, so a restored note can look older than it is.
- **Dream title:** `Muninn dream`. Older titles: `Muninn 作夢`, `Muninn 週整理`; their open-item lists were headed 〈待確認〉 or 待翰翰確認.
- **Report** `MEMORY.md`'s line count against the layout's cap.
