# Physical AI & Humanoid Robotics — Essentials

This repository contains the source code for an AI-native textbook on Physical AI and Humanoid Robotics. The project features a Docusaurus frontend for content delivery and a FastAPI backend for an embedded RAG (Retrieval Augmented Generation) chatbot.

## Features

- **AI-Native Textbook**: 6 short chapters covering Introduction to Physical AI, Basics of Humanoid Robotics, ROS 2 Fundamentals, Digital Twin Simulation, Vision-Language-Action Systems, and Capstone: Simple AI-Robot Pipeline.
- **Modern UI**: Built with Docusaurus v2, featuring a clean, minimal design and auto-generated sidebar.
- **Embedded RAG Chatbot**: A FastAPI microservice powers a RAG chatbot that answers questions exclusively from the textbook content.
- **Free-Tier Friendly**: Designed to operate within free-tier limits of cloud services (Qdrant, Neon).
- **Optional Localization & Personalization**: Support for Urdu translation and personalized learning experiences based on user skill levels and interests.

## Getting Started

### Prerequisites

- Node.js (for Docusaurus frontend)
- Python 3.11+ (for FastAPI backend and ingestion scripts)
- Git

### Local Development

1.  **Clone the repository**:
    ```bash
    git clone git@github.com:YOURUSER/physical-ai-textbook.git
    cd physical-ai-textbook
    ```

2.  **Frontend Setup (Docusaurus)**:
    ```bash
    cd frontend
    npm install
    npm start
    ```
    (Access the Docusaurus site at `http://localhost:3000`)

3.  **Backend Setup (FastAPI)**:
    ```bash
    cd backend
    python -m venv .venv
    source .venv/bin/activate # or .venv\Scripts\activate for Windows
    pip install -r requirements.txt
    uvicorn app.main:app --reload
    ```
    (Access the FastAPI docs at `http://localhost:8000/docs`)

4.  **Content Ingestion (Example)**:
    ```bash
    cd ingest
    # Example: Convert PDF to markdown
    python convert_pdf_to_md.py --input ../assets/Hackathon\ I-\ Physical\ AI\ \&\ Humanoid\ Robotics\ Textbook.pdf --output ../frontend/docs/chapters

    # Example: Chunk and embed markdown content
    # Ensure QDRANT_URL and other environment variables are set in your backend/.env
    python chunk_and_embed.py --input ../frontend/docs/chapters --qdrant-url $QDRANT_URL --embed-model <your-embedding-model>
    ```

## Deployment

CI/CD pipelines are configured via GitHub Actions for automated building and deployment to GitHub Pages for the frontend, and to Railway/Render (free tier) for the backend.

## Contributing

Contributions are welcome! Please refer to the `CONTRIBUTING.md` (if available) for guidelines.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
