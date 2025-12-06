# Backend API Documentation

This directory contains documentation for the FastAPI backend API.

## Endpoints

- `/health` (GET): Basic health check.
- `/readiness` (GET): Application readiness check, including database and Qdrant connections.
- `/ingest` (POST): Document ingestion endpoint.
- `/embed` (POST): Embedding generation endpoint.
- `/retrieve` (POST): Document retrieval endpoint.
- `/chat` (POST): Chat interface for RAG.

Further details on each endpoint, request/response schemas, and authentication will be added as the API develops.
