---
id: 0003
title: Textbook Generation Plan
stage: plan
date: 2025-12-06
surface: agent
model: claude-sonnet-4-5-20250929
feature: 001-textbook-rag
branch: 001-textbook-rag
user: unknown
command: /sp.plan
labels: ["plan", "design"]
links:
  spec: specs/001-textbook-rag/spec.md
  ticket: null
  adr: null
  pr: null
files:
- specs/001-textbook-rag/plan.md
tests:
- None
---

## Prompt

textbook-generation

Phases:
Phase 0 — Prep (local)
  - Create repo skeleton
  - Add Docusaurus site and minimal homepage
  - Add README and license

Phase 1 — Content Generation
  - Generate chapter outlines and pages (6 chapters, short pages)
  - Convert PDF / course brief into markdown (use provided PDF as canonical source). :contentReference[oaicite:3]{index=3}

Phase 2 — Frontend features
  - Implement Docusaurus theme customizations
  - Add Select → Ask floating UI component
  - Add language toggle and personalization UI

Phase 3 — Backend & RAG
  - FastAPI service skeleton
  - Ingest pipeline: md → chunks → embeddings → qdrant
  - Retrieval & chat endpoints
  - Integration tests with a test model (local mock)

Phase 4 — CI / Deploy
  - GitHub Actions for build & deploy to gh-pages
  - Deploy backend to Railway / Render (free tier)
  - Document env vars and health checks

Phase 5 — Optional features & polish
  - Urdu translations
  - Better-Auth integration
  - Demo video and submission assets

Milestones & Deliverables:
- M1 (end Phase 0): Repo + Docusaurus basic site
- M2 (end Phase 1): All chapters in markdown
- M3 (end Phase 3): RAG backend working with test embeddings
- M4 (end Phase 4): Frontend + backend deployed and integrated
- M5: Final acceptance QA tests passed

Local quickstart commands (Unix-like, adjust for Windows PowerShell):
1) Clone repo scaffold:
   git clone git@github.com:YOURUSER/physical-ai-textbook.git
   cd physical-ai-textbook

2) Frontend (Docusaurus):
   npx create-docusaurus@latest website classic
   cd website
   yarn install
   yarn start

3) Backend (FastAPI):
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   uvicorn app.main:app --reload

4) Ingest pipeline (example):
   python ingest/convert_pdf_to_md.py --input ../assets/Hackathon\ I- Physical\ AI\ &\ Humanoid\ Robotics\ Textbook.pdf --output content/chapters
   python ingest/chunk_and_embed.py --input content/chapters --qdrant-url $QDRANT_URL --embed-k

## Response snapshot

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

## Outcome

- ✅ Impact: Detailed implementation plan generated, outlining phases, technical context, and project structure.
- 🧪 Tests: N/A, planning phase.
- 📁 Files: `specs/001-textbook-rag/plan.md` created.
- 🔁 Next prompts: User to initiate `/sp.tasks`.
- 🧠 Reflection: Successfully translated spec into an actionable plan, including constitution checks and project structure.

## Evaluation notes (flywheel)

- Failure modes observed: `create-phr.sh` script not found, requiring agent-native fallback.
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Ensure all internal scripts are available or provide clear fallback instructions within the command.
