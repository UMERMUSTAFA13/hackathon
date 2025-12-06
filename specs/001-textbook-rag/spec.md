# Feature Specification: Textbook Generation

**Feature Branch**: `001-textbook-rag`
**Created**: 2025-12-06
**Status**: Draft
**Input**: User description: "Feature: textbook-generation

Objective:
Produce a complete, unambiguous specification for building an AI-native textbook with embedded RAG chatbot that is free-tier friendly, easy to build, and GitHub Pages deployable.

Book Content:
- 6 chapters; each chapter is short (3–6 pages), each page ≤ 800–1,200 words.
- Assets: diagrams (SVG), code snippets, command-line steps, glossary, and 2–3 exercises per chapter.
- Provide an ISBN-like local identifier for each chapter page for deterministic chunking.

Structure & UI:
- Docusaurus v2 with theme override for a minimal reading UI.
- Auto-generated sidebar grouped by chapter.
- Top header: search (Docusaurus local search), "Ask" floating button, language toggle (English / Urdu), login button (optional Better-Auth).
- Inline "Select → Ask" widget: user can highlight text and press Ask; widget sends selected text + question to RAG backend.

RAG Backend:
- FastAPI microservice providing:
  - Document ingestion endpoint (ingest markdown/HTML pages into embedding store).
  - Embedding endpoint (use OpenAI small embedding or open-source sentence-transformer).
  - Retrieval endpoint (Qdrant cloud free tier).
  - Chat endpoint: accepts user query + optional selection; retrieves top N chunks and returns combined context to LLM.
- Database: Neon serverless Postgres for metadata & user profiles (free tier).
- Vector DB: Qdrant Cloud free tier for embeddings.
- LLM: For free tier, support both Claude/Gemini (user-provided API keys) or smaller hosted model; integration layer abstracts model provider.
- Security: store user API keys encrypted in Neon (or prompt users to input ephemeral keys).

Embedding & Chunking:
- Chunk size: 450–750 tokens with 20% overlap.
- Embedding model: small embedding (cost-aware) with fallback to open-source model if user chooses.
- Minimal vectors per page: 1–3 vectors depending on page length.

Select-text behavior:
- If user selects text, RAG retrieval must be constrained to the selected chunk(s) only.
- If no selection, search the entire textbook corpus.

Translation & Personalization (Optional):
- Urdu toggle: pre-generate Urdu translations (via a translation pipeline) and store alternate versions per page; toggle switches the source used for embedding & RAG.
- Personalization: When the user signs up (Better-Auth), store their background and offer "personalize" button which filters examples and exercises based on skill level (Beginner/Intermediate/Advanced).

Dev/Build:
- CI: GitHub Actions to build Docusaurus and run deploy to gh-pages.
- Backend CI: Tests, type checks, container build pushing to Docker Hub or direct deploy to Railway/Render.
- Health checks & environment variables documented.

Operational (free-tier):
- Default settings point to Qdrant free cloud + Neon free tier.
- Document ingestion scripts can run locally and push to Qdrant.
- Provide a "cost & ops" guide for teams that want to scale beyond free tier.

Deliverables:
- README with full setup steps and scripts
- `ingest/` scripts: parse md → chunk → em"

## User Scenarios & Testing

### User Story 1 - Read Textbook and Ask RAG (Priority: P1)

As a student, I want to read the textbook content and ask questions to an embedded AI chatbot. The chatbot should only answer based on the textbook content, providing immediate clarification without external sources.

**Why this priority**: This is the core value proposition of an AI-native textbook. It directly addresses the learning objective and provides immediate utility.

**Independent Test**: A user can navigate to any chapter page, read the content, and ask a question to the "Ask" button in the header or by selecting text. The chatbot's response is accurate and derived solely from the book.

**Acceptance Scenarios**:

1.  **Given** I am on a textbook page, **When** I click the "Ask" button in the header and type a question, **Then** the chatbot responds with an answer based *only* on the textbook content.
2.  **Given** I am on a textbook page, **When** I highlight a section of text and click the "Ask" widget, **Then** the chatbot responds with an answer based *only* on the selected text.

---

### User Story 2 - Browse Textbook Content (Priority: P1)

As a student, I want to easily navigate through 6 short chapters, each with diagrams, code, exercises, and a glossary, using a clean and minimal UI.

**Why this priority**: Essential for content consumption and a good reading experience. Without easy navigation, the core content is inaccessible.

**Independent Test**: A user can access the Docusaurus site, see an auto-generated sidebar grouped by chapters, and navigate to any chapter/page. The content renders correctly with all assets.

**Acceptance Scenarios**:

1.  **Given** I access the textbook, **When** the page loads, **Then** I see a Docusaurus v2 UI with a minimal theme and an auto-generated sidebar.
2.  **Given** I click on a chapter in the sidebar, **When** the chapter page loads, **Then** I see the chapter content, including diagrams, code snippets, and exercises.

---

### User Story 3 - Ingest New Textbook Content (Priority: P2)

As an author, I want to ingest new or updated markdown textbook pages into the RAG backend, ensuring they are chunked and embedded correctly.

**Why this priority**: This enables content updates and scalability for authors, though it's not a direct end-user feature.

**Independent Test**: An author can run the `ingest/` scripts locally, and a new markdown page is successfully processed, chunked, embedded, and available for retrieval in the RAG chatbot.

**Acceptance Scenarios**:

1.  **Given** a new markdown page is created, **When** the ingestion script is run, **Then** the page is chunked into 450-750 token segments with 20% overlap.
2.  **Given** new chunks are generated, **When** the embedding endpoint is called, **Then** the chunks are embedded using the specified model and stored in Qdrant.

---

### User Story 4 - Translate Textbook Content (Priority: P3 - Optional)

As an Urdu-speaking student, I want to toggle the textbook content to display in Urdu.

**Why this priority**: This is an optional enhancement for accessibility.

**Independent Test**: A user can click a language toggle button, and the textbook content (text, diagrams, etc.) switches to its pre-generated Urdu translation.

**Acceptance Scenarios**:

1.  **Given** I am on a textbook page, **When** I click the "Urdu" language toggle, **Then** the page content changes to its Urdu translation.

---

### User Story 5 - Personalize Learning Experience (Priority: P3 - Optional)

As a logged-in student, I want to personalize the examples and exercises based on my skill level (Beginner/Intermediate/Advanced) using a "personalize" button.

**Why this priority**: This is an optional enhancement for a tailored learning experience.

**Independent Test**: A logged-in user can select a skill level, and the displayed examples and exercises dynamically filter to match that level.

**Acceptance Scenarios**:

1.  **Given** I am a logged-in user with a set skill level, **When** I view an exercise, **Then** the exercise presented is relevant to my skill level.

---

### Edge Cases

- What happens when a search query yields no results from the RAG backend?
- How does the system handle very long user queries to the RAG backend?
- What happens if the embedding service or vector database is temporarily unavailable during ingestion or retrieval?
- How are API keys for LLMs securely managed if the user provides ephemeral keys?
- What if a chapter page is empty or contains malformed markdown?
- What if a selected text snippet is too short or too long for effective RAG retrieval?

## Requirements

### Functional Requirements

- **FR-001**: The system MUST render textbook content using Docusaurus v2 with a minimal theme.
- **FR-002**: The system MUST automatically generate a sidebar grouped by chapter.
- **FR-003**: The system MUST include a top header with search functionality (Docusaurus local search), an "Ask" floating button, and a language toggle.
- **FR-004**: The system MUST provide an inline "Select → Ask" widget allowing users to highlight text and query the RAG backend with the selected text.
- **FR-005**: The RAG backend MUST expose a FastAPI microservice with endpoints for document ingestion, embedding, retrieval, and chat.
- **FR-006**: The RAG backend MUST use Qdrant Cloud free tier as the vector database for embeddings.
- **FR-007**: The RAG backend MUST use Neon serverless Postgres (free tier) for metadata and user profiles.
- **FR-008**: The RAG backend MUST support LLMs from Claude/Gemini/OpenAI (via user-provided API keys), with an abstraction layer for model providers. The system will strictly require users to supply their own API keys.
- **FR-009**: The system MUST store user API keys encrypted in Neon or prompt users for ephemeral keys.
- **FR-010**: The embedding model MUST be an open-source sentence-transformer by default for zero-cost operation, with an option for users to configure OpenAI small-embedding.
- **FR-011**: Content chunking MUST use a size of 450–750 tokens with 20% overlap.
- **FR-012**: The system MUST generate 1–3 vectors per page/chunk for embeddings.
- **FR-013**: When text is selected, RAG retrieval MUST be constrained to the selected chunk(s) only.
- **FR-014**: When no text is selected, RAG retrieval MUST search the entire textbook corpus.
- **FR-015 (Optional)**: The system SHOULD provide an Urdu language toggle, switching between English and Urdu. Urdu translations will be pre-generated during content build and stored as separate markdown files to ensure RAG correctness and performance.
- **FR-016 (Optional)**: The system SHOULD allow logged-in users to personalize examples and exercises based on skill level. User signup will collect `skill_level`, `primary_language`, `hardware_access` (e.g., [PC/Jetson/Cloud]), and `interests` (e.g., [ROS/Isaac/VLA]) for personalization.
- **FR-017**: The system MUST use GitHub Actions for CI/CD to build Docusaurus and deploy to GitHub Pages.
- **FR-018**: The backend CI MUST include tests, type checks, and container builds pushing to Docker Hub or direct deploy to Railway/Render.
- **FR-019**: The project MUST provide a README with full setup steps and ingestion scripts.
- **FR-020**: The `ingest/` scripts MUST parse markdown, chunk content, and embed it into the vector store.

### Key Entities

- **Chapter**: Represents a section of the textbook. Attributes include title, order, and a collection of pages.
- **Page**: A single unit of content within a chapter. Attributes include ISBN-like local identifier, content (markdown), associated assets (diagrams, code), exercises, and optional Urdu translation.
- **Chunk**: A segment of a page's content, used for RAG. Attributes include text, embedding vector, and source (page ID, chapter ID).
- **User**: A reader of the textbook. Attributes include user ID, login credentials (if Better-Auth), and optional personalization preferences (skill level, language).
- **Query**: A user's question to the RAG chatbot. Attributes include text, optional selected text context, and response.

## Success Criteria

### Measurable Outcomes

- **SC-001**: The Docusaurus site successfully builds and deploys to GitHub Pages within standard free-tier CI limits.
- **SC-002**: The RAG chatbot consistently answers user queries accurately, drawing information exclusively from the textbook content (verified in both full corpus and selected text modes).
- **SC-003**: The Docusaurus UI is clean, responsive, and provides an intuitive reading experience across desktop and mobile devices.
- **SC-004**: The entire RAG backend operates within the constraints of free-tier cloud services (Qdrant, Neon, selected LLM providers) with minimal associated costs.
- **SC-005**: The `ingest/` scripts successfully process all 6 textbook chapters into the RAG backend without manual intervention, ready for retrieval.
- **SC-006 (Optional)**: The Urdu language toggle accurately switches content between English and Urdu translations.
- **SC-007 (Optional)**: User personalization for examples and exercises dynamically filters content based on selected skill levels.
