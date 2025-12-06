<!--
Sync Impact Report:
Version change: None -> 1.0.0
Modified principles:
  - None (new constitution)
Added sections:
  - Project Overview
  - Core Principles
  - Governance
Removed sections:
  - None
Templates requiring updates:
  - .specify/templates/plan-template.md: ⚠ pending review
  - .specify/templates/spec-template.md: ⚠ pending review
  - .specify/templates/tasks-template.md: ⚠ pending review
  - .specify/templates/commands/*.md: ⚠ pending review
Follow-up TODOs:
  - Review and update all dependent templates to align with the new constitution.
-->
# Physical AI & Humanoid Robotics — Essentials Constitution

## Project Overview

**Purpose**: Create a short, clean, professional AI-Native textbook based on the Physical AI & Humanoid Robotics course. The book must serve as a fast, simple, high-quality learning resource built with a modern Docusaurus UI and a fully integrated free-tier RAG chatbot (Qdrant + Neon + FastAPI). RAG answers ONLY from the book text.

**Scope**: Book: 6 short chapters: 1. Introduction to Physical AI 2. Basics of Humanoid Robotics 3. ROS 2 Fundamentals 4. Digital Twin Simulation (Gazebo + Isaac) 5. Vision-Language-Action Systems 6. Capstone: Simple AI-Robot Pipeline - Clean, minimal Docusaurus UI with auto sidebar - RAG chatbot integrated into the published book - Optional Urdu translation and per-user personalization buttons - Free-tier friendly architecture, minimal embeddings, no heavy GPU required for base functionality

## Core Principles

### Simplicity, Accuracy, Minimalism
The textbook and its accompanying tools MUST prioritize simplicity in design and content, ensuring accuracy of information, and maintaining a minimalist aesthetic for optimal learning.

### Fast builds and deploys (GitHub Pages)
The Docusaurus site MUST be optimized for fast build times and seamless deployment to GitHub Pages, facilitating rapid iteration and accessibility.

### Free-tier architecture and minimal embeddings
The entire system, including the RAG chatbot backend, MUST adhere to a free-tier compatible architecture, utilizing minimal embeddings to reduce operational costs and resource requirements.

### RAG answers restricted to book text and selected text snippets
The RAG chatbot's responses MUST be strictly confined to the content within the textbook and explicitly selected text snippets, preventing external information retrieval.

## Governance

**Amendment Procedure**: Amendments to this constitution require a documented proposal, review by project stakeholders, and approval by the project lead. All changes MUST be versioned.

**Versioning Policy**: The constitution follows semantic versioning: MAJOR for backward-incompatible changes, MINOR for new principles/sections, and PATCH for clarifications/typo fixes.

**Compliance Review**: All development work, including code changes and new features, MUST be reviewed for compliance with the principles outlined in this constitution.

**Version**: 1.0.0 | **Ratified**: 2025-12-06 | **Last Amended**: 2025-12-06
