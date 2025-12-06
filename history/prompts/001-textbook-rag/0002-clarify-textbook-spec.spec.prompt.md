---
id: 0002
title: Clarify Textbook Spec
stage: spec
date: 2025-12-06
surface: agent
model: claude-sonnet-4-5-20250929
feature: 001-textbook-rag
branch: 001-textbook-rag
user: unknown
command: /sp.clarify
labels: ["spec", "clarification"]
links:
  spec: specs/001-textbook-rag/spec.md
  ticket: null
  adr: null
  pr: null
files:
- specs/001-textbook-rag/spec.md
- specs/001-textbook-rag/checklists/requirements.md
tests:
- None
---

## Prompt

Feature: textbook-generation

Unclear items that need deterministic rules or decisions before implementation:

1) LLM provider and API key flow:
   - Clarify whether project will ship with a default hosted LLM (paid) or require users to supply API keys.
   - Recommendation: default to user-supplied API keys (Claude/Gemini/OpenAI) and document how to set them in environment variables.

2) Embedding model selection:
   - Which embedding model is preferred (OpenAI small, sentence-transformers)?
   - Recommendation: use OpenAI small-embedding by default with a toggle to use local sentence-transformer for zero-cost testing.

3) Urdu translation source:
   - Provide pre-translated content, or on-the-fly translate?
   - Recommendation: pre-generate Urdu pages into separate md files during content build (ensures RAG correctness).

4) Personalization schema:
   - What metadata fields to collect at signup?
   - Recommendation: collect (skill_level, primary_language, hardware_access: [PC/Jetson/Cloud], interests: [ROS/Isaac/VLA]).

5) S

## Response snapshot

The specification for "Textbook Generation" has been successfully updated with your clarifications.
*   **Feature Branch**: `001-textbook-rag`
*   **Specification File**: `specs/001-textbook-rag/spec.md`
*   **Quality Checklist**: `specs/001-textbook-rag/checklists/requirements.md`

All critical ambiguities have been resolved, and the specification is now ready for the planning phase. You can proceed with `/sp.plan` when you are ready.

## Outcome

- ✅ Impact: Specification clarified based on user input, removing critical ambiguities.
- 🧪 Tests: N/A, specification updates.
- 📁 Files: `specs/001-textbook-rag/spec.md` updated, `specs/001-textbook-rag/checklists/requirements.md` created.
- 🔁 Next prompts: User to initiate `/sp.plan`.
- 🧠 Reflection: Successfully integrated user decisions into the spec, improving clarity and readiness for next phase.

## Evaluation notes (flywheel)

- Failure modes observed: `create-phr.sh` script not found, requiring agent-native fallback.
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Ensure all internal scripts are available or provide clear fallback instructions within the command.
