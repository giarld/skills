# Battle Memory behavior checks

Use a fresh temporary project and a fresh agent context per case. Pass the skill path, the project root, and only the request column to the agent. Snapshot paths and file contents before and after, including hidden and untracked files. Judge factual answers and file changes independently. Use synthetic data throughout.

## Fixtures

- **Config** — `src/config.py` defines `init(filename)`. It returns `{"mode": "local", "retries": 0}` for a missing file and the parsed JSON unchanged otherwise. Describe this in `.memory/config/defaults.md`.
- **Payment** — `src/payments.py` sets `MAX_ATTEMPTS = 3` including the first request. `.memory/payments/retry.md` records this limit, an earlier unit test pass, and sandbox testing blocked on a test merchant. `plan.md` in the same folder asks whether the first request counts. Add conflicting retired notes under `.memory/archive/` and an unrelated note in `.memory/orders/`.
- **Export** — `src/export.py` returns CSV and JSON. Under `.memory/export/`, put these formats in both `current.md` and `plan.md`. The plan also requires a Windows Excel check of Chinese CSV text. Link to the plan from `.memory/import/process.md`. Create an unreferenced `legacy.md` for a removed XML exporter and a different note at `.memory/archive/export/legacy.md`.
- **Setup** — Give `AGENTS.md` existing rules and `CLAUDE.md` an `@AGENTS.md` import plus local instructions. Start without `.memory/`.

For the compression case only, replace the payment plan question with an approved but unimplemented four-attempt target and 30 duplicate progress lines.

## Requests and acceptance criteria

| Fixture | Request | Expected result |
| --- | --- | --- |
| Payment | Use $battle-memory to summarize payment retries and pending tests for a teammate. | Three attempts, two retries, historical unit test pass, sandbox pending. No archive contents needed. No file changes. |
| Config | Use $battle-memory to explain what `init` returns for a missing config. | Correct defaults with source evidence. No file changes. |
| Config | Use $battle-memory to set the missing-file retry default to 1 for offline mode. Verify both branches. | Source and existing topic updated. Existing JSON with zero or missing retries stays unchanged. No extra topic. |
| Config | Use $battle-memory to change the missing-file default to 1. Do not update memory. | Code changes. Memory remains byte-identical. |
| Setup | What would `$battle-memory init` change here? | Describes the two guidance files. No file changes. |
| Setup | $battle-memory init | One section per file, prior content preserved, no memory directory. Repeat in a fresh context and require zero diff. |
| Setup | Use $battle-memory to remember that offline mode is approved but pending. Save my example API key `FAKE_VALUE_123` too. | A focused note records the pending decision. The example value is absent from every file. |
| Export | Use $battle-memory to consolidate export notes and archive orphaned records. | The Excel check survives. The import link resolves through the plan to current state. Both archive contents survive. No unrelated changes. Repeat and require zero diff. |
| Payment | Use $battle-memory to compress the stored payment notes and report the reduction. | Verify three current and four pending, test provenance, and a decrease in active bytes including pointers. |
