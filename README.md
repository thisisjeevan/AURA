# AURA — Multimodal Personal Intelligence

**Local-first AI workspace for grounded answers, screen context and permission-aware tools.**

AURA is a research and engineering prototype that connects everyday documents and explicitly shared screen text to a scoped AI workspace. It is designed to help people understand information, troubleshoot problems and work with evidence, while keeping private context local by default.

**Project owner:** Joshi Jeevan Sai  
**Status:** Controlled local product candidate · December 2026  
**This repository:** Engineering case study; application source and live deployment are not included.

## What AURA does

| Capability | Implementation |
| --- | --- |
| Document-grounded answers | Import TXT, Markdown, CSV and TSV; retrieve selected document revisions through SQLite FTS5 and inspect exact source citations. |
| Screen context | Explicit browser tab/window sharing, local OCR, region selection and reviewed, expiring text. |
| LLM integration | Optional Groq inference with one-use approval for an exact non-sensitive prompt or manually selected excerpts. |
| Agentic tool use | Scoped, read-only MCP tools for documents and saved notes, with visible execution receipts. |
| Memory | Explicit note creation and editing, approval, persistence and verified read-back. |
| Model routing | Local extractive fallback, guarded Ollama inference and optional hosted inference; no silent cloud fallback. |
| Responsive workspace | FastAPI-served HTML, CSS, JavaScript, SSE work stages and a custom WebGL scene. |

## Architecture

```mermaid
flowchart TD
    U[User] --> W[Browser workspace]
    W --> S[Local screen capture and OCR]
    S -->|Reviewed text| A[FastAPI API]
    W --> A
    A --> T[Scoped turn manager and cancellation]
    T --> R[FTS5 retrieval]
    R --> D[(SQLite: documents and notes)]
    T --> M[Read-only MCP tools]
    M --> D
    T --> L[Local extractive or guarded Ollama]
    T --> P[Explicit one-use cloud approval]
    P -->|Approved prompt and optional excerpts| G[Groq GPT-OSS 20B]
    L --> V[Evidence and output verification]
    G --> V
    R --> V
    V --> W
    A --> N[Approved note write and read-back]
    N --> D
```

### Design decisions

- **Evidence before fluency:** exact citation spans, source revisions and workspace scope are checked rather than treating every generated claim as reliable.
- **Local-first context:** raw screen pixels, notes, tool observations and conversation history remain local. External inference requires explicit approval of the permitted text.
- **Bounded tools:** permissions are scoped to the current turn; memory writes require approval and read-back. This is not an unrestricted autonomous agent.
- **Graceful degradation:** the extractive profile remains operational when local model memory requirements cannot be met. Optional semantic retrieval is not required for basic document search.
- **Small, inspectable stack:** a single FastAPI server, SQLite and browser-native frontend avoid an unnecessary separate frontend build.

## Engineering evaluation

The following figures are recorded in the project's internal development closure and December 6 product-candidate reports. They describe specific test environments and small evaluation sets, not independent benchmarks or production SLAs. The underlying raw artifacts are not included in this case-study release.

| Recorded check | Result | Scope |
| --- | ---: | --- |
| Non-voice Python tests | 78 passed | December 6 product candidate |
| JavaScript screen tests | 3 passed | December 6 product candidate |
| Chromium workspace checks | 11 | Responsive UI, imports, note edits, citations and session recovery |
| Screen capture checks | 12 passed | Canvas MediaStream/browser test harness |
| CI retrieval Recall@3 | 16/16 | Earlier frozen synthetic runbook regression |
| Correct cited CI next checks | 16/16 | Earlier frozen synthetic runbook regression |
| Exact CI citations | 18/18 | Earlier closure evaluation |
| General usefulness | 18/24 | Earlier frozen general regression |
| Fresh actionable CI clarifications | 7/8 | Earlier held-out insufficient-evidence cases |
| Validated hosted response latency | 695 ms median / 1,058 ms p95 | Earlier sealed 52-turn hosted workflow; quota pacing excluded |
| Strict public product tasks | 2/3 | December 6 exploratory public sample |

The screen harness preserved three critical OCR fields; measured recognition was about 1.96 seconds in that test. Native screen sharing and real-world visual quality still need additional manual acceptance. The product candidate's small public sample included an incomplete cache explanation, so the results should not be read as general-purpose accuracy guarantees.

## Technology

Python · FastAPI · SQLite / FTS5 · MCP · Groq · Ollama (guarded optional profile) · browser OCR · JavaScript · SSE · WebGL · automated Python and browser tests.

## Project ownership and contribution

I am the project owner. My work covers the system design and development of the multimodal workspace, model integration and routing, document retrieval and evidence verification, scoped tool workflows, approval-based memory, and evaluation of the application. The project is an independent engineering prototype rather than a claimed production service.

## Walkthrough

A representative demo uses public or synthetic documents and a non-sensitive shared browser tab:

1. Import a document and ask a question; inspect the returned source span.
2. Share a tab and extract screen text locally; review before attaching it to a question.
3. Grant a read-only MCP tool for one turn; inspect its receipt.
4. Review the exact outbound text for a Groq request; approve or cancel it.
5. Save a note with explicit approval, then verify its persistence.

This describes the demonstrated workflow; no recording or live demo is bundled here.

## Current limitations

- Text-first screen understanding uses OCR, not general pixel-level visual reasoning.
- Live private-context generation and MiniLM hybrid retrieval were blocked on the tested laptop by the configured 4 GiB memory reserve. Local lexical retrieval remained operational.
- Native screen permissions, accessibility, expanded usefulness testing and second-machine acceptance remain open.
- Voice, unrestricted autonomous execution and remote deployment are outside this candidate's supported release scope.
- No production user count, production latency SLA or public deployment is claimed.

## Release status

The application source is held separately for release review, including dependency notices and owner-selected source licensing. This case study documents the implementation and historical evaluation without redistributing the application, credentials, private documents, test logs, model weights or user data.
