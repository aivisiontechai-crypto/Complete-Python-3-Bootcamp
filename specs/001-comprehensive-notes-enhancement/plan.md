# Plan 001

Constitution check: passes I–VII (interleaved, scratch-complete, docs-authoritative, preserve original, safe examples, measured validation, muse-upgrade only).

Approach: JSON-only notebook transformation (parse cells, insert markdown/code cells at heading anchors, annotate outdated cells in place). Parallel batches by section, disjoint paths. New sections 20–31 authored as fresh notebooks with distributed A–L cells. Integrator validates repo-wide, writes progress/final reports, snapshot-pushes changed UTF-8 files to muse-upgrade via GitHub connector (16 MiB limit: clear the 20 MB embedded image output in 14-Working-with-Images overview, content otherwise preserved).

Risks: templated filler (mitigate: topic-specific authoring per notebook, word/uniqueness measurement), broken original code (document, never silently remove; intentional-error cells labelled), external-service cells (scraping/email/GUI: explain + safe local alternative, do not execute).
