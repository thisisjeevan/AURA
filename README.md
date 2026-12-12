<div align="center">

# AURA

### Multimodal Personal Intelligence

**Your context. Your control. Intelligence with evidence.**

A local-first AI workspace for grounded answers, screen context and permission-aware tool use.

![Status](https://img.shields.io/badge/status-active%20development-2563eb)
![Testing](https://img.shields.io/badge/testing-controlled%20validation-0f766e)
![Python](https://img.shields.io/badge/Python-3.10-3776ab?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-scoped%20tools-555555)

[Capabilities](#what-aura-does) · [Architecture](#architecture) · [Evaluation](#engineering-evaluation) · [Roadmap](#release-roadmap)

</div>

---

> **Currently under development and testing.** A working local product candidate has completed automated verification. Further real-world testing, reliability improvements and release preparation are planned. A public demo and sanitized source release are intended to follow once the remaining acceptance and publication checks are complete. No fixed release date has been announced.

## Overview

AURA explores how a personal AI assistant can understand the context people intentionally share, retrieve relevant information, and use tools without compromising their control over sensitive data. Rather than sending an entire workspace to a model, it separates local evidence, approved cloud requests, tool permissions and persistent memory.

The current prototype connects documents and explicitly reviewed screen text to a single conversational workspace. It supports practical tasks such as understanding technical documentation, troubleshooting and recalling approved notes.

**Project owner:** Joshi Jeevan Sai  
**Current milestone:** Controlled local product candidate · December 2026  
**Repository:** Public engineering preview; application source and live demo are not yet included.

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

## Product walkthrough

A representative demo uses public or synthetic documents and a non-sensitive shared browser tab:

1. Import a document and ask a question; inspect the returned source span.
2. Share a tab and extract screen text locally; review before attaching it to a question.
3. Grant a read-only MCP tool for one turn; inspect its receipt.
4. Review the exact outbound text for a Groq request; approve or cancel it.
5. Save a note with explicit approval, then verify its persistence.

The [demo recording guide](DEMO-GUIDE.md) describes how the working local prototype can be demonstrated with public or synthetic inputs. A reviewed recording is planned; no live demo is available yet.

## Current limitations

- Text-first screen understanding uses OCR, not general pixel-level visual reasoning.
- Live private-context generation and MiniLM hybrid retrieval were blocked on the tested laptop by the configured 4 GiB memory reserve. Local lexical retrieval remained operational.
- Native screen permissions, accessibility, expanded usefulness testing and second-machine acceptance remain open.
- Voice, unrestricted autonomous execution and remote deployment are outside this candidate's supported release scope.
- No production user count, production latency SLA or public deployment is claimed.

## Release roadmap

| Milestone | Status |
| --- | --- |
| Local workspace, document retrieval and citation inspection | Implemented |
| Screen OCR, scoped MCP and approved memory workflows | Implemented; automated checks recorded |
| Optional, explicitly reviewed hosted inference | Implemented; controlled evaluation recorded |
| Native screen sharing, accessibility and broader real-world testing | Under development / validation |
| Public walkthrough and reviewed demo recording | Planned |
| Sanitized application source and dependency/license review | Planned |
| Public deployment | Not yet scheduled |

The application source is held separately for release review, including dependency notices and owner-selected source licensing. This repository will serve as the public project overview as development progresses. The next intended public milestone is a reviewed demo and source preview, subject to the remaining checks.

---

<div align="center">

**AURA · An independent engineering project by Joshi Jeevan Sai**

Built around grounded intelligence, privacy and human control.

</div>
