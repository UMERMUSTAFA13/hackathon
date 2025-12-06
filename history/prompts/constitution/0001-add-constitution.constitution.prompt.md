---
id: 0001
title: Add Constitution
stage: constitution
date: 2025-12-06
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: master
user: unknown
command: /sp.constitution
labels: ["constitution", "initial-setup"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
- .specify/memory/constitution.md
tests:
- None
---

## Prompt

Project Name: Physical AI & Humanoid Robotics — Essentials

Purpose:
Create a short, clean, professional AI-Native textbook based on the Physical AI & Humanoid Robotics course.
The book must serve as a fast, simple, high-quality learning resource built with a modern Docusaurus UI
and a fully integrated free-tier RAG chatbot (Qdrant + Neon + FastAPI). RAG answers ONLY from the book text.

Scope:
- Book: 6 short chapters:
  1. Introduction to Physical AI
  2. Basics of Humanoid Robotics
  3. ROS 2 Fundamentals
  4. Digital Twin Simulation (Gazebo + Isaac)
  5. Vision-Language-Action Systems
  6. Capstone: Simple AI-Robot Pipeline
- Clean, minimal Docusaurus UI with auto sidebar
- RAG chatbot integrated into the published book
- Optional Urdu translation and per-user personalization buttons
- Free-tier friendly architecture, minimal embeddings, no heavy GPU required for base functionality

Core Principles:
- Simplicity, Accuracy, Minimalism
- Fast builds and deploys (GitHub Pages)
- Free-tier architecture and minimal embeddings
- RAG answers restricted to book text and selected text snippets

Key Features:
- Docusaurus textbook + auto sidebar
- Embedded RAG chatbot (Qdrant cloud free tier + Neon serverless Postgres + FastAPI)
- Select-text → Ask AI (highlight text in Docusaurus and query RAG restricted to selection)
- Lightweight embeddings (sentence transformers or OpenAI small embedding model)
- Optional: Urdu translate toggle, curriculum personalization per user

Constraints & Non-goals:
- No heavy GPU inference on free tier (heavy training or Isaac Sim full workloads are out of scope; link to cloud instructions instead)
- RAG must prioritize local/book content (no web browsing for answers)
- Keep embeddings small (limit to ~1–3 vectors per page/chunk)

Success Criteria:
- Docusaurus site builds and deploys to GitHub Pages
- RAG chatbot answers only from textbook content (tested using selection mode)
- Clean, responsive UI (desktop + mobile)
- Free-tier compatible backend and minimal cost

## Response snapshot

The project constitution has been created successfully.

**New Version**: 1.0.0 (initial creation)
**Files flagged for manual follow-up**:
*   .specify/templates/plan-template.md
*   .specify/templates/spec-template.md
*   .specify/templates/tasks-template.md
*   .specify/templates/commands/*.md

Please review and update these dependent templates to align with the new constitution.

**Suggested commit message**: `docs: add constitution v1.0.0 (initial creation)`

## Outcome

- ✅ Impact: Project constitution defined, providing foundational principles and guidelines.
- 🧪 Tests: None directly applicable, but constitution will guide future testing efforts.
- 📁 Files: .specify/memory/constitution.md created/updated.
- 🔁 Next prompts: User will review the constitution and flagged templates.
- 🧠 Reflection: Successfully established initial project governance.

## Evaluation notes (flywheel)

- Failure modes observed: `create-phr.sh` script not found, requiring agent-native fallback.
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Ensure all internal scripts are available or provide clear fallback instructions within the command.
