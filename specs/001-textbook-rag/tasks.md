# Tasks: Textbook Generation

**Feature Branch**: `001-textbook-rag`
**Date**: 2025-12-06
**Spec**: `specs/001-textbook-rag/spec.md`
**Plan**: `specs/001-textbook-rag/plan.md`

## Summary

This document outlines the detailed implementation tasks for the AI-native textbook with an embedded RAG chatbot, structured by user stories and priorities. Tasks are presented in an executable checklist format.

## Phase 1: Setup

- [x] T001 Create repo `physical-ai-textbook` on GitHub.
- [x] T002 Add `.gitignore` to repository root.
- [x] T003 Add `LICENSE` (MIT) to repository root.
- [x] T004 Add `README.md` to repository root.

## Phase 2: Foundational (Docusaurus Base Setup)

- [x] T005 Setup Docusaurus site in `frontend/` folder. (commands in plan.md)
- [x] T006 Create Docusaurus home page in `frontend/src/pages/index.md`.
- [x] T007 Implement Docusaurus auto sidebar generation in `frontend/docusaurus.config.js`.

## Phase 3: User Story 2 - Browse Textbook Content (P1)

**Goal**: Enable users to easily navigate and consume textbook content.
**Independent Test**: User can access the Docusaurus site, see an auto-generated sidebar, and navigate to any chapter/page. Content renders correctly with all assets.

- [x] T008 [US2] Create 6 chapter pages (markdown) in `frontend/docs/chapterX/pageY.md`.
- [x] T009 [US2] Add diagrams (SVG) placeholders within chapter markdown files.
- [x] T010 [US2] Add exercises and solutions placeholders (appendix) within chapter markdown files.
- [x] T011 [US2] Create frontmatter (title, slug, id) for every page in `frontend/docs/chapterX/pageY.md`.
- [x] T012 [P] [US2] Implement Docusaurus theme customizations in `frontend/src/css/custom.css` (or similar).

## Phase 4: User Story 3 - Ingest New Textbook Content (P2)

**Goal**: Enable authors to ingest new or updated textbook content.
**Independent Test**: An author can run the `ingest/` scripts locally, and a new markdown page is successfully processed, chunked, embedded, and available for retrieval in the RAG chatbot.

- [x] T013 [US3] Convert uploaded PDF into chapter markdown (verify content & paraphrase) into `ingest/scripts/convert_pdf_to_md.py`.
- [x] T014 [US3] Implement chunking & embedding script in `ingest/scripts/chunk_and_embed.py`.
- [x] T015 [US3] Create FastAPI skeleton in `backend/src/main.py`.
- [x] T016 [US3] Implement `/ingest` (POST) endpoint in `backend/src/api/ingest.py`.
- [x] T017 [US3] Implement `/embed` (POST) endpoint in `backend/src/api/embed.py`.
- [x] T018 [US3] Add Qdrant client integration in `backend/src/services/qdrant_client.py`.
- [x] T019 [US3] Add Neon Postgres client integration for metadata and optional user accounts in `backend/src/services/neon_db.py`.

## Phase 5: User Story 1 - Read Textbook and Ask RAG (P1)

**Goal**: Enable students to ask questions to an embedded AI chatbot based on textbook content.
**Independent Test**: User can navigate to any chapter page, read the content, and ask a question to the "Ask" button or selected text. Chatbot's response is accurate and derived solely from the book.

- [x] T020 [P] [US1] Create floating Ask button UI component in `frontend/src/components/AskButton.js`.
- [x] T021 [P] [US1] Create Select → Ask widget UI component in `frontend/src/components/SelectAskWidget.js`.
- [x] T022 [US1] Implement `/retrieve` (POST) endpoint in `backend/src/api/retrieve.py`.
- [x] T023 [US1] Implement `/chat` (POST) endpoint in `backend/src/api/chat.py`.
- [x] T024 [US1] Integrate Ask button and selection widget with RAG backend via frontend services in `frontend/src/services/rag_api.js`.

## Phase 6: User Story 4 - Translate Textbook Content (P3 - Optional)

**Goal**: Allow Urdu-speaking students to view content in Urdu.
**Independent Test**: User can click a language toggle button, and the textbook content switches to its pre-generated Urdu translation.

- [x] T025 [P] [US4] Add Urdu toggle UI stub in `frontend/src/components/LanguageToggle.js`.
- [x] T026 [P] [US4] Implement Urdu pre-translation pipeline (if not part of ingestion) in `ingest/scripts/translate_content.py`.

## Phase 7: User Story 5 - Personalize Learning Experience (P3 - Optional)

**Goal**: Offer personalized examples and exercises based on skill level.
**Independent Test**: Logged-in user can select a skill level, and displayed examples/exercises dynamically filter to match.

- [x] T027 [P] [US5] Add personalization button per chapter (UI) in `frontend/src/components/PersonalizationButton.js`.
- [x] T028 [US5] Implement placeholder API for personalization (if needed) in `backend/src/api/personalization.py`.
- [x] T029 [US5] Integrate Better-Auth for sign-up (optional) in `backend/src/services/auth.py` and `frontend/src/components/Auth.js`.

## Phase 8: Security & Ops

- [x] T030 Create `.env.sample` with required variables in repository root.
- [x] T031 Implement GitHub Actions for frontend build + gh-pages deploy in `.github/workflows/frontend_deploy.yml`.
- [x] T032 Deploy backend to Railway/Render (free tier) and document health checks in `docs/deployment_guide.md`.
- [ ] T033 Add backend tests & docs in `backend/tests/` and `backend/docs/`.

## Phase 9: Optional Features & Polish

- [ ] T034 Create demo video script in `docs/demo_script.md`.
- [ ] T035 Record 90s demo video.

## Phase 10: Acceptance / QA

- [ ] T036 Build & deploy Docusaurus to GitHub Pages, verify `SC-001`.
- [ ] T037 Ingest content, run retrieval QA tests to verify `SC-002`.
- [ ] T038 Selection-mode test passes: selection limits retrieval scope, verify `SC-002`.
- [ ] T039 Urdu toggle works (if implemented), verify `SC-006`.

## Task Dependencies

- Phase 1 (Setup) -> All other phases
- Phase 2 (Foundational) -> Phases 3, 4, 5, 6, 7
- Phase 3 (User Story 2 - Browse Textbook Content) -> Phase 5 (User Story 1 - Read Textbook and Ask RAG) (for content to query)
- Phase 4 (User Story 3 - Ingest New Textbook Content) -> Phase 5 (User Story 1 - Read Textbook and Ask RAG) (for RAG data)

## Parallel Execution Examples

**Within Phase 3 (User Story 2 - Browse Textbook Content)**:
- T008, T009, T010, T011 (Content creation can happen in parallel)
- T012 (Theme customization can be done alongside content creation)

**Within Phase 4 (User Story 3 - Ingest New Textbook Content)**:
- T013, T014 (Script development can happen in parallel)
- T015, T016, T017 (FastAPI skeleton and initial endpoints can be developed in parallel)

**Within Phase 5 (User Story 1 - Read Textbook and Ask RAG)**:
- T020, T021 (Frontend UI components can be developed in parallel)
- T022, T023 (Backend retrieval and chat endpoints can be developed in parallel)

**Cross-Phase Parallelism (after foundational setup)**:
- Frontend development (Phase 3) can run in parallel with early Backend development (Phase 4).

## Implementation Strategy

The implementation will follow an iterative approach, prioritizing core user stories first to deliver an MVP. User Story 2 (Browse Textbook Content) and User Story 3 (Ingest New Textbook Content) provide the foundational content and RAG data, enabling User Story 1 (Read Textbook and Ask RAG) to become functional. Optional features will be integrated in later stages.

**Estimated smallest testable slice (MVP)**:
- Docusaurus site with 6 chapters deployed.
- FastAPI local ingest + embeddings to local Qdrant (or mock).
- Ask widget sending query to `/chat` endpoint, returning context-limited reply.
