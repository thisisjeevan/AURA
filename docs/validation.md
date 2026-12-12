# Engineering validation

**Scope:** Internal development closure and 6 December 2026 local product candidate.

The figures below are historical project-reported results, not independent benchmarks, production SLAs, or evidence of a general-release product. Raw transcripts, test logs and source artifacts are not published in this repository.

## Product candidate · 6 December 2026

| Area | Recorded outcome | Evaluation context |
| --- | --- | --- |
| Python | 78 non-voice tests passed | Exact outbound payloads, scope/digest checks, revocation and memory updates |
| JavaScript | 3 screen tests passed | Browser-side screen handling |
| Chromium | 11 workspace checks | Imports, note edits, citations, responsive layout, keyboard commands and session recovery |
| Screen capture | 12 checks passed; 3 board states | Canvas MediaStream test harness, simulated track-ended events |
| OCR | 3 critical fields preserved; ~1.96 s recognition | Controlled screen harness; not arbitrary desktop content |
| Local retrieval | 3/3 expected documents ranked first; 3.6–5.0 ms | Small public query sample |
| Hosted document tasks | 2/3 strict passes | Small exploratory public sample |
| Hosted validated responses | 528–651 ms | Three final public requests |
| Scoped MCP reads | ~1.44 s source read; ~1.31 s note read | Includes child-process startup |

One public task omitted the required cache-validation explanation despite selecting and citing the correct directive. These small samples cannot establish general-purpose accuracy.

## Earlier closure evaluation

| Metric | Recorded result | Scope |
| --- | --- | --- |
| General usefulness | 18/24 | Frozen general regression |
| Recall@3 | 16/16 | Frozen synthetic CI/runbook retrieval cases |
| Correct cited next check | 16/16 | Same CI regression |
| Exact CI citations | 18/18 | Earlier closure evaluation |
| Supported substantive CI claims | 20/20 | Reviewed substantive claims |
| Actionable clarifications | 7/8 | Fresh CI insufficient-evidence cases |
| Validated hosted latency | 695 ms median; 1,058 ms p95 | Sealed 52-turn workflow, excluding quota pacing |

The earlier evaluation covered 112 actual hosted calls across three runs, with zero recorded expenditure on the authorized free plan. Timing excludes OCR and private local inference. A single transcript reviewer and small, partly replayed evaluation sets limit generalizability. Exact citations establish provenance, not the correctness of every inference.

## Remaining acceptance work

- Headed browser tab/window sharing, native Stop behavior and OCR on unfamiliar permitted content.
- Accessibility, second-machine testing and expanded task-level usefulness assessment.
- Private-context generation and hybrid retrieval on a host that meets model admission requirements.
- Reviewed public demo, source sanitization and dependency/license review before distribution.

The current Windows host did not meet the configured 4 GiB model-memory reserve; private-context Ollama generation and live MiniLM hybrid retrieval remained blocked. The FTS5 extractive path remained operational.

The current release is an engineering preview, not an independently reproduced or production-qualified benchmark.
