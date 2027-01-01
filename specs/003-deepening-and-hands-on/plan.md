# Plan — Spec 003

1. Audit: measure markdown words, cells and exercise headings per notebook; list thinnest.
2. Author section-specific content banks (mental model, execution/internals, edge cases/debugging, real-world, 6 escalating exercises with solutions) for all 38 sections + Jupyter guide.
3. Generator inserts, per notebook, short cells in the original pattern at distributed points (after opening, mid-notebook, before closing) tailored with the notebook's own headings, plus a hands-on lab before the closing/takeaways. Thin notebooks receive the full bank; already-long notebooks receive a trimmed set so length stays usable.
4. Validate nbformat + syntax-check new solution code; re-audit; update README and FINAL_QUALITY_REPORT with measured before/after.
5. Snapshot-push changed files to `muse-upgrade` only; verify remote head and a sample notebook; record sync entry.

Constitution check: attribution preserved, no fabricated outputs (solutions labelled, illustrative framework code marked), JSON-only handling of original notebooks, honest measured reporting.
