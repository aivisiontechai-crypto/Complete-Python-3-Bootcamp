# Spec 003 — Deepening and Hands-On Pass

## Why
Learner feedback after Specs 001–002: notes still not detailed enough and hands-on practice still not enough. Measured before this pass: 170 notebooks, 278,688 markdown words, median 1,374 words/notebook, minimum 735.

## User stories
- P1: As a learner, every notebook — including assessments, homework, solutions and projects — explains the mental model, execution flow, edge cases/debugging and real-world use in the original short interleaved pattern, not a template block.
- P1: As a learner, every notebook ends with a substantial escalating hands-on lab (basic → intermediate → advanced → mini-project) with requirements, sample input/output, hints and collapsed solutions I can attempt before revealing.
- P2: As a maintainer, additions are measured (words, exercises, validation) and recorded; main/develop stay at the fork point; work lands only on `muse-upgrade`.

## Acceptance criteria
- Median markdown words/notebook rises substantially (target ≥ 1,900) and minimum rises (target ≥ 1,450).
- Every notebook gains interleaved deepening cells distributed through the notebook and an 6-exercise hands-on lab with solutions.
- No top-of-notebook notes block; no emoji/A–L template headings; original cells, order and attribution preserved.
- All notebooks pass nbformat validation; new solution code is syntax-checked; original notebook code is not executed (JSON-only processing).
- README/final quality report updated with measured before/after.
