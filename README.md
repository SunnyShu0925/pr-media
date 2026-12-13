# PR #219869 — rendered before/after: `docs/cli/mcp/transports.md`

Rendered from the real docs-site build (`docs:build:preview`) at the PR head vs the published page on docs.openclaw.ai (rendered 2026-12-13).

- **before-published-stdio-table.png** — published page: the Stdio field table lists `cwd / workingDirectory` as valid fields, but the MCP server schema rejects `workingDirectory` (`Unrecognized key`).
- **after-pr-stdio-table.png** — PR head: the table lists only `cwd`.
- **after-pr-retired-alias-note.png** — PR head: new note documenting `workingDirectory` as a retired alias, the schema rejection message, and `openclaw doctor --fix` migration.
# PR #219870 — rendered before/after: `docs/concepts/qa-e2e-automation/operator-flow.md`

Rendered from the real docs-site build at the PR head vs the published page on docs.openclaw.ai (rendered 2026-12-13).

- **before-published-force-exit-paragraph.png** — published page: documents `OPENCLAW_QA_MATRIX_DISABLE_FORCE_EXIT` and a forced clean exit; the variable is read nowhere in the runtime.
- **after-pr-corrected-paragraph.png** — PR head: the paragraph states the actual behavior — the command exits normally after artifacts flush; errors are reported through the standard error path and set exit code 1.
