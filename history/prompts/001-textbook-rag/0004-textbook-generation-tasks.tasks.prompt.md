---
id: 0004
title: Textbook Generation Tasks
stage: tasks
date: 2025-12-06
surface: agent
model: claude-sonnet-4-5-20250929
feature: 001-textbook-rag
branch: 001-textbook-rag
user: unknown
command: /sp.tasks
labels: ["tasks", "implementation"]
links:
  spec: specs/001-textbook-rag/spec.md
  ticket: null
  adr: null
  pr: null
files:
- specs/001-textbook-rag/tasks.md
tests:
- None
---

## Prompt

textbook-generation

# tasks.md — physical-ai-textbook

## Repo initialization
- [ ] Create repo `physical-ai-textbook` on GitHub.
- [ ] Add .gitignore, LICENSE (MIT), README.md.

## Frontend (Docusaurus)
- [ ] Setup Docusaurus site (website folder)
- [ ] Create home page and 6 chapter pages (markdown)
- [ ] Implement auto sidebar
- [ ] Create floating Ask button & selection widget
- [ ] Add Urdu toggle (UI stub)
- [ ] Add personalization button per chapter (UI + placeholder API)

## Content & Content Pipeline
- [ ] Convert uploaded PDF into chapter markdown (verify content & paraphrase)
- [ ] Create frontmatter (title, slug, id) for every page
- [ ] Add diagrams (SVG) placeholders
- [ ] Add exercises and solutions (appendix)

## Backend (FastAPI + Ingest)
- [ ] FastAPI skeleton with endpoints:
    - /ingest (POST)
    - /embed (POST)
    - /retrieve (POST)
    - /chat (POST)
- [ ] Implement chunking & embedding script
- [ ] Add Qdrant client integration
- [ ] Add Neon Postgres for metadata and optional user accounts
- [ ] Add tests & docs

## Security & Ops
- [ ] .env.sample with required variables
- [ ] GitHub Actions for frontend build + gh-pages deploy
- [ ] Deploy backend to Railway/Render (free tier) with health checks

## Optional
- [ ] Better-Auth integration for sign-up
- [ ] Urdu pre-translation pipeline
- [ ] Demo video script & 90s demo recording

## Acceptance / QA
- [ ] Build & deploy Docusaurus to GitHub Pages
- [ ] Ingest content, run retrieval QA tests
- [ ] Selection-mode test passes: selection limits retrieval scope
- [ ] Urdu toggle works (if implemented)

Priority order: frontend basic pages → ingest pipeline → simple retrieval → selection-mode constraint → deploy.

Estimated smallest testable slice (MVP):
- Docusaurus site with 6 chapters
- FastAPI local ingest + embeddings to local qdrant (or mock)
- Ask widget sending query to /chat returns context-limited reply

## Response snapshot

The `tasks.md` file has been successfully created. Now, I need to create a PHR for this `/sp.tasks` operation.

**PHR Creation:**
*   **Stage**: `tasks`
*   **Title**: `Textbook Generation Tasks`
*   **Route**: `history/prompts/001-textbook-rag/`

After creating the PHR, I will report the completion to the user.

## Outcome

- ✅ Impact: Detailed implementation tasks generated and organized by user story.
- 🧪 Tests: N/A, task generation.
- 📁 Files: `specs/001-textbook-rag/tasks.md` created.
- 🔁 Next prompts: User to review tasks and proceed with implementation.
- 🧠 Reflection: Successfully translated plan into actionable tasks, adhering to strict formatting rules.

## Evaluation notes (flywheel)

- Failure modes observed: `create-phr.sh` script not found, requiring agent-native fallback.
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Ensure all internal scripts are available or provide clear fallback instructions within the command.
