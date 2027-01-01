# Spec 002 — One-Stop Convergence (Speckit analyze/converge on Spec 001)

## Analyze findings (measured 2027-01-01, muse-upgrade @654f565)
- 147 notebooks, 197,750 markdown words, median 1,286/notebook, min 776. Depth is real but templated headings repeat; role tracks (28–31, median ~973–1,106), OOP (05, median 983), Generators (11, 908), Images (14, 880) are thinnest.
- Coverage gaps vs complete Python curriculum (mention counts): metaclass 0, weakref 0, bytearray/memoryview 0, pattern matching/match 0–1, abstract base 0, classmethod 0, operator overload 0, encapsulation 2, design patterns/SOLID/clean code 0, profiling/cProfile/optimization 0, subprocess 1, Git/Linux/CLI thin, matplotlib/seaborn/scikit-learn/statistics thin, SQLite/SQLAlchemy/DB depth thin, security thin, GraphQL/WebSocket/Celery absent (awareness only).
- Verdict: strong core+modern+role curriculum, NOT yet one-stop complete Python.

## User stories
- P1 Learner: every major Python area has a detailed, interleaved notebook path scratch→advanced.
- P1 Job-seeker: role tracks deepened to interview/production depth.
- P2 Maintainer: measured before/after, remaining gaps named honestly.

## Functional requirements
FR1 Add sections 32–35: Advanced OOP & Internals; Modern Python & Stdlib Mastery; Software Engineering & Performance; Data, Databases & ML Foundations. Each notebook: objectives/prereqs, concept/internals, syntax, progressive worked examples (safe, deterministic, expected output), pitfalls/debugging, real-world, best practices, interview Q&A with answers, exercises+separate solutions, takeaways. Interleaved cells, no top block, ≥1,200 markdown words each.
FR2 Deepen thinnest existing: sections 05 OOP, 11 Generators, 14 Images, 28–31 role tracks with interleaved deep-dive cells (topic-specific, not template filler).
FR3 Update README roadmap + documentation/FINAL_QUALITY_REPORT.md addendum with before/after counts and remaining gaps.
FR4 Validate: nbformat all, compile new code cells, execute safe new examples, no placeholder.
FR5 Push muse-upgrade only; main/develop untouched.
## Success criteria
SC1 ≥160 notebooks, median markdown ≥1,250, thinnest section median ≥1,050.
SC2 Named gap topics each ≥5 substantive mentions in dedicated notebooks.
SC3 100% nbformat pass; remaining gaps explicitly listed (not claimed complete beyond evidence).

## Pattern audit (user correction: "you broke pattern he was writing notes")
Original Pierian pattern (106 notebooks, median md cell 20 words): logo/copyright cell → `# Title` (+ short intro or rules bullets) → `## Topic` → 1–3 short sentences → tiny code cell → output cell → one-line bridge ("Here we assigned…", "Let's assign…") → repeat; `### Pros and Cons` bullets; `## Simple Exercise`; closing "Great! You should now understand… Up next, we'll learn about X!"
Our Spec-001 insertions broke it: 844 emoji/template cells (📘 Objectives, 🔍 Deep dive, 🧠 Mental model, ⚠️ Pitfalls, 🎤 Interview Q&A, ✦ A–L headings in 25–57 notebooks each), dense paragraphs interrupting tiny steps.
FR6 (new): Restore pattern — strip emoji/A–L template headings everywhere, retitle insertions as natural `##/###` topic sections in Pierian voice, split dense inserted cells into short paragraphs/bullets, keep all detailing content, keep original cells/order/closing flow. New sections 32–35 written in original pattern from the start.
