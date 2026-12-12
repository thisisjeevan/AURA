<div align="center">

# A U R A

### Multimodal Personal Intelligence

**Context-aware AI. Grounded in evidence. Controlled by you.**

A local-first intelligence workspace for documents, screen context,<br>
LLM-assisted reasoning and permission-aware tools.

![Development status](https://img.shields.io/badge/STATUS-ACTIVE_DEVELOPMENT-2563EB?style=flat-square)
![Release stage](https://img.shields.io/badge/RELEASE-ENGINEERING_PREVIEW-475569?style=flat-square)

[Overview](#overview) &nbsp;·&nbsp; [Capabilities](#capabilities) &nbsp;·&nbsp; [Architecture](#system-architecture) &nbsp;·&nbsp; [Validation](#engineering-validation) &nbsp;·&nbsp; [Roadmap](#release-roadmap)

</div>

---

> [!IMPORTANT]
> **AURA is currently under active development and testing.** A working local prototype has completed controlled automated validation. Broader real-world testing and release preparation remain in progress. A reviewed public demo and sanitized source preview are planned as the next milestones, subject to successful acceptance checks.

## Overview

AI assistants are most useful when they understand the context in which people work. Yet access to documents, screen content and persistent memory creates a fundamental engineering challenge: how to make context available without surrendering control over it.

AURA explores a practical answer through a unified, local-first workspace that retrieves relevant evidence, interprets deliberately shared screen text, integrates language models and executes explicitly authorized tools.

Its design prioritizes three principles:

| Intelligence | Trust | Control |
| :--- | :--- | :--- |
| Contextual retrieval and model-assisted reasoning | Inspectable citations and scoped evidence | Explicit permissions, memory approval and reviewed external requests |

**Current milestone:** December 2026 local product candidate. This repository is the public engineering preview; the application source and live demo are not yet available.

## Capabilities

| Capability | Current implementation |
| --- | --- |
| **Contextual intelligence** | Document ingestion, scoped FTS5 retrieval, source revision tracking and exact citation inspection. |
| **Multimodal context** | Deliberate tab/window sharing, local OCR, region selection and reviewable, expiring screen text. |
| **LLM orchestration** | Local extractive fallback, optional guarded Ollama inference and Groq integration with explicit payload approval. |
| **Agentic tools** | Turn-scoped, read-only MCP tools for documents and saved notes, with visible execution receipts. |
| **Persistent memory** | Explicit note creation and editing, scoped persistence and verified read-back. |
| **Interactive workspace** | Responsive browser-native interface, SSE progress updates, cancellation, session recovery and a custom WebGL scene. |

The current implementation is text-first: it extracts screen text through OCR rather than performing general pixel-level visual reasoning. Private generative inference and optional local semantic retrieval require an admitted model host.

## System architecture

```mermaid
flowchart TD
    U[User] --> W[Workspace]
    W --> S[Local screen OCR]
    S -->|Reviewed text| T[Scoped turn manager]
    W --> T
    T --> R[Document retrieval]
    T --> M[Scoped MCP tools]
    R --> D[(SQLite)]
    M --> D
    T --> L[Local provider]
    T --> P[Explicit payload approval]
    P --> G[Hosted LLM]
    R --> V[Evidence verification]
    L --> V
    G --> V
    V --> W
    W --> N[Approved memory changes]
    N --> D
```

**Key engineering decisions**

- **Local-first by default:** raw screen pixels, saved notes, conversation history and tool observations are excluded from hosted requests.
- **Explicit cloud boundaries:** only a reviewed non-sensitive prompt and optionally selected document excerpts can cross the hosted inference boundary.
- **Evidence-aware responses:** source scope, revisions and exact citation spans are checked.
- **Bounded execution:** tool reads are scoped to a turn; memory changes require explicit approval and read-back.
- **Graceful degradation:** lexical retrieval remains available when local model resources are insufficient, without silent cloud fallback.

[Read the architecture and trust-boundary reference](docs/architecture.md)

## Engineering validation

<div align="center">

| 78 | 3 | 12 |
| :---: | :---: | :---: |
| Python tests passed | JavaScript screen tests passed | Screen capture checks passed |

</div>

Selected recorded results from the December 6 product candidate and earlier controlled closure evaluation:

| Evaluation | Result |
| --- | ---: |
| Chromium workspace checks | 11 |
| Synthetic CI retrieval Recall@3 | 16/16 |
| Correct cited CI next checks | 16/16 |
| Exact CI citations | 18/18 |
| General task usefulness | 18/24 |
| Fresh actionable CI clarifications | 7/8 |
| Validated hosted response latency | 695 ms median · 1,058 ms p95 |

These are historical, internal results from specific controlled test sets. The latency measurement covers an earlier sealed 52-turn hosted workflow, excluding quota pacing; it is not an end-to-end production SLA. The latest public task sample achieved 2/3 strict passes. Further testing is necessary before general release.

[See evaluation methodology, limitations and acceptance gates](docs/validation.md)

## Technology stack

| Layer | Technologies |
| --- | --- |
| Application | Python, FastAPI |
| Intelligence | Groq, optional guarded Ollama, optional MiniLM |
| Retrieval and memory | SQLite, FTS5, source-level citation checks |
| Tool integration | Model Context Protocol (MCP) |
| Interface | HTML, CSS, JavaScript, WebGL, browser-local OCR |
| Delivery and verification | Server-Sent Events, Python tests, Chromium browser tests |

## Release roadmap

- [x] Local workspace, document retrieval and citation inspection
- [x] Scoped MCP reads and approval-based persistent memory
- [x] Screen OCR and reviewed context attachment
- [x] Approval-bound hosted LLM integration
- [x] Controlled automated verification
- [ ] Broader real-world testing, accessibility and native screen acceptance
- [ ] Reviewed public walkthrough and demo recording
- [ ] Sanitized source publication and dependency/license review

Public demo and source availability will follow the remaining validation and publication checks. No release date is committed.

## Project ownership

**Joshi Jeevan Sai** · Independent AI engineering project

My contributions span system architecture, application development, model integration and routing, retrieval and citation verification, MCP workflows, permission boundaries, persistent memory and systematic evaluation.

## Repository guide

| Resource | Description |
| --- | --- |
| [Architecture](docs/architecture.md) | System components, context boundaries and provider policy |
| [Validation](docs/validation.md) | Recorded results, methodology and remaining acceptance work |
| [Demo guide](DEMO-GUIDE.md) | Planned walkthrough using public or synthetic inputs |

The current repository contains project documentation only. Application source, model artifacts and private evaluation records are not distributed as part of this preview.

---

<div align="center">

**AURA** — An exploration of useful, trustworthy personal intelligence.

</div>
