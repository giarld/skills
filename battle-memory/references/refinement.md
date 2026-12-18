# Refine stored memory

Apply the skill's evidence and privacy rules throughout. Preserve the facts a future agent needs to act, including outstanding obligations.

## Establish scope

- Use the requested files, domain, or age range. For a broad request with a clear topic, start in that subtree. If the scope is unclear, clarify before rewriting unrelated topics. Review the entire store only for an explicit whole-project request.
- Start with active names, headings, and links. For age-based requests, use the supplied threshold or review the oldest candidates first. Modification time helps order the review but cannot establish truth or completion.
- Check relevant source, tests, docs, and linked records before resolving discrepancies. Search for incoming links to paths you may move or replace, including references outside the target subtree. Leave unrelated files untouched.
- For compression, measure the original active Markdown bytes in scope, excluding `.memory/archive/`. Use the same scope afterward, including new records and pointers.

## Consolidate or archive

- **Duplicates and outdated claims** — Prefer one existing, searchable current record. Merge distinct facts, decision rationale, source and docs references, and validation evidence. Remove repeated dialogue, abandoned steps, and transient output. Flag a superseded claim only if it could mislead future work.
- **Plans** — Verify completion against implementation and later evidence. Keep pending targets separate from current behavior. Carry forward missing tests, approvals, risks, and next actions before replacing an old plan. A completed implementation can still need manual acceptance.
- **Old paths** — Keep a short, one-way relative link to the current record when superseding a note. Preserve referenced anchors where needed. Avoid chains, cycles, and links from the current record back to superseded instructions. Skip pointers already pointing to the right destination.
- **Orphans** — A missing source path alone is insufficient. Check for renames, live documentation, related tasks, incoming links, and unresolved work. Leave uncertain records in place and report what is unknown.
- **Archives** — Move confirmed orphans or records selected for archival to `.memory/archive/<original-relative-path>`, preserving the hierarchy under `.memory/`. Compare any existing destination first. Reuse identical content, otherwise choose a distinct name without overwriting history. Preserve inbound links with a pointer if needed. Rebase relative links that would break after the move. Never discard the only copy of useful information.

## Check the result

Verify destinations, changed links, and pending items. A repeat pass with unchanged evidence should make no edits. For compression, compare active bytes before and after. If a concise record cannot safely shrink, leave it alone. Explain any growth needed for an independently requested correction or reorganization. Do not count moving still-needed facts out of view as compression.

Report the affected paths, what was consolidated, superseded, archived, or left unresolved, and any requested compression measurements. Do not create a separate memory of the cleanup.
