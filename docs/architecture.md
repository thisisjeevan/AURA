# Architecture and trust boundaries

AURA is a text-first workspace served by a loopback FastAPI application. Its browser-native frontend handles screen capture and local OCR. SQLite stores workspace-scoped documents, source revisions and explicitly saved notes.

```mermaid
flowchart LR
    U[User] --> W[Browser workspace]
    W --> S[Local capture and OCR]
    S -->|Reviewed text| A[FastAPI]
    W --> A
    A --> T[Scoped turn manager]
    T --> R[FTS5 retrieval]
    T --> M[Scoped read-only MCP]
    R --> D[(SQLite)]
    M --> D
    T --> L[Local extractive or guarded Ollama]
    T --> P[One-use payload review]
    P -->|Approved prompt and optional excerpts| G[Groq]
    R --> V[Evidence and response verification]
    L --> V
    G --> V
    V --> W
    A --> N[Approved memory write and read-back]
    N --> D
```

## Design principles

| Boundary | Implementation |
| --- | --- |
| Workspace isolation | Exact loopback origin, session and server-side workspace scope; CSRF protection for mutations. |
| Screen evidence | Browser-local OCR, reviewed text, expiry and invalidation; raw pixels are excluded from hosted prompts. |
| Retrieval | FTS5 lexical candidates from selected document revisions; optional guarded local embeddings; exact citation spans and source revisions are checked. |
| Tool execution | Turn-scoped read permissions; MCP source/note reads with receipts. Not unrestricted autonomous execution. |
| Memory | Exact preview, explicit approval and verified read-back for note changes. |
| Hosted inference | Explicit non-sensitive payload approval; expiring, single-use request bound to session and workspace. Only approved prompt and optional reviewed excerpts are allowed. |
| Cancellation | Revokes unused approval and stops local waiting; cannot recall bytes already sent to a provider. |
| Local inference | Guarded loopback Ollama; memory admission and local extractive fallback rather than silent cloud fallback. |

## Provider policy

Local mode can work with selected documents, approved screen text, notes and authorized local tool results. The optional hosted path accepts the reviewed question and at most two manually selected non-sensitive document excerpts. It does not automatically send screen OCR, conversation history, saved notes or tool results.

The current prototype relies on text extraction, not pixel-level visual reasoning. Private generative inference and local hybrid retrieval require a suitable host; the tested laptop did not meet the configured model memory reserve.

See [validation](validation.md) for measured outcomes and outstanding acceptance work.
