# Implementation Plan: Textbook Generation

**Branch**: `001-textbook-rag` | **Date**: 2025-12-06 | **Spec**: `specs/001-textbook-rag/spec.md`
**Input**: Feature specification from `/specs/001-textbook-rag/spec.md`

**Note**: This template is filled in by the `/sp.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

This plan outlines the implementation of an AI-native textbook featuring a Docusaurus frontend and a FastAPI-based RAG backend, designed for free-tier compatibility and GitHub Pages deployment. The primary goal is to provide a comprehensive learning resource with an interactive chatbot that answers exclusively from the textbook content.

## Technical Context

**Language/Version**: Python 3.11+ (FastAPI), JavaScript/TypeScript (Docusaurus v2)
**Primary Dependencies**: FastAPI, Docusaurus, Qdrant client, Neon Postgres client, sentence-transformers (for embeddings)
**Storage**: Neon serverless Postgres (metadata, user profiles), Qdrant Cloud (vector embeddings)
**Testing**: `pytest` for Python backend, Docusaurus internal testing for frontend.
**Target Platform**: GitHub Pages (frontend deployment), Railway/Render (backend deployment)
**Project Type**: Web application (frontend + backend)
**Performance Goals**: Fast builds and deploys to GitHub Pages; RAG query responses under 2-3 seconds for a good user experience.
**Constraints**: Entire system must operate within free-tier limits of selected cloud services (Qdrant, Neon, LLM providers). Minimal embeddings (1-3 vectors per page/chunk). No heavy GPU inference for base functionality.
**Scale/Scope**: 6 short chapters (3-6 pages each, 800-1200 words per page). Support for diagrams, code snippets, glossary, and exercises. Initial focus on English content with optional Urdu translation and personalization.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- [x] **Simplicity, Accuracy, Minimalism**: The plan adheres to these by focusing on a minimal Docusaurus UI, free-tier architecture, and restricting RAG responses to book content only. This ensures a straightforward learning resource and efficient resource usage.
- [x] **Fast builds and deploys (GitHub Pages)**: The choice of Docusaurus and GitHub Actions for CI/CD directly supports fast build times and seamless deployment to GitHub Pages.
- [x] **Free-tier architecture and minimal embeddings**: The architecture explicitly targets free-tier cloud services (Qdrant, Neon) and mandates minimal embedding usage to align with this principle.
- [x] **RAG answers restricted to book text and selected text snippets**: The RAG backend design (ingestion, retrieval, and chat endpoints) is specifically crafted to enforce this restriction, ensuring authoritative answers from the textbook content.

## Project Structure

### Documentation (this feature)

```text
specs/001-textbook-rag/
├── plan.md              # This file (/sp.plan command output)
├── research.md          # Phase 0 output (/sp.plan command)
├── data-model.md        # Phase 1 output (/sp.plan command)
├── quickstart.md        # Phase 1 output (/sp.plan command)
├── contracts/           # Phase 1 output (/sp.plan command)
└── tasks.md             # Phase 2 output (/sp.tasks command - NOT created by /sp.plan)
```

### Source Code (repository root)

```text
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

ingest/
└── scripts/
```

**Structure Decision**: The project will adopt a monorepo structure with distinct `frontend/` (Docusaurus), `backend/` (FastAPI), and `ingest/` directories. This separates concerns, allows independent development/deployment of frontend and backend, and provides a clear location for content ingestion scripts.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| N/A | N/A | N/A |
