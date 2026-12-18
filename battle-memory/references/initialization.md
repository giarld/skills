# Initialize Battle Memory

Use the requested project root, defaulting to the current repository. By default, maintain a single `## Battle Memory` section in each of `AGENTS.md` and `CLAUDE.md`. Honor a narrower target if requested.

1. Read the target files first. Create a missing file in UTF-8 without BOM. Keep an existing `@AGENTS.md` import in `CLAUDE.md` and include the section there as well.
2. Adapt the template below to the project's language and style. Replace existing Battle Memory guidance in place or append it if absent. A section ends at the next heading of the same or higher level outside code fences, or at end of file. Preserve project-specific instructions, unrelated formatting, and line endings. Leave an equivalent section unchanged.
3. Confirm each target has one section, unrelated content is intact, and a repeat run would produce no diff. Report created, updated, and unchanged files. Do not create `.memory/` or seed records unless separately requested.

## Template

```markdown
## Battle Memory

Use the battle-memory skill automatically for project changes, handoffs, and cross-context continuation. Read only relevant active `.memory/` records and project docs. Check important claims against the implementation.

Answer questions, reviews, and chat summaries without editing files unless changes are also requested. After project changes, save new durable knowledge in the relevant `.memory/` record. Keep verified behavior, pending decisions, and validation status distinct. Only reorganize stored records when asked.

Keep notes concise and tied to source paths. Omit secrets, raw configuration values, private data, and chat logs.
```
