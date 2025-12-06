# Backend Deployment Guide (Railway/Render)

This guide provides instructions for deploying the FastAPI backend to a free-tier platform like Railway or Render, along with details on health checks.

## 1. Choose Your Platform (Railway or Render)

Both Railway and Render offer free tiers suitable for this project. The general steps are similar.

### Railway Deployment (Example)

1.  **Sign up/Log in**: Go to [Railway.app](https://railway.app/) and sign up or log in.
2.  **New Project**: Click "New Project" and choose "Deploy from GitHub Repo" or "Empty Project".
3.  **Connect GitHub (if applicable)**: If deploying from a repository, connect your GitHub account and select this repository.
4.  **Configure Service**:
    *   **Build Command**: `pip install -r requirements.txt` (assuming `requirements.txt` is in your `backend/` directory)
    *   **Start Command**: `uvicorn app.main:app --host 0.0.0.0 --port $PORT` (adjust `app.main:app` if your FastAPI app entry point is different)
    *   **Root Directory**: Set this to `backend/` (or wherever your `backend` folder is located in the repo).
5.  **Environment Variables**:
    *   Add all variables from your `.env.sample` (e.g., `QDRANT_URL`, `LLM_API_KEY`, `NEON_DATABASE_URL`, `FASTAPI_SECRET_KEY`, `EMBEDDING_MODEL_NAME`).
    *   Ensure these are correctly set up in Railway's variables section.
6.  **Database (Neon)**: Integrate your Neon PostgreSQL database by adding the `NEON_DATABASE_URL` environment variable. Railway also has a PostgreSQL offering if you prefer to use theirs.
7.  **Deploy**: Trigger the deployment.

### Render Deployment (Example)

1.  **Sign up/Log in**: Go to [Render.com](https://render.com/) and sign up or log in.
2.  **New Web Service**: Click "New" -> "Web Service".
3.  **Connect GitHub**: Connect your GitHub account and select this repository.
4.  **Configure Service**:
    *   **Root Directory**: Set this to `backend/`.
    *   **Runtime**: Python 3
    *   **Build Command**: `pip install -r requirements.txt`
    *   **Start Command**: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
    *   **Environment Variables**: Add all necessary environment variables from `.env.sample`.
    *   **Database (Neon)**: Integrate your Neon PostgreSQL database by adding the `NEON_DATABASE_URL` environment variable.
5.  **Deploy**: Trigger the deployment.

## 2. Health Checks

The FastAPI backend includes standard health check endpoints to monitor its status.

### `/health` (GET)

*   **Description**: A simple endpoint to check if the application is running and responsive.
*   **Response**: `{"status": "ok"}` with a `200 OK` status code.

### `/readiness` (GET)

*   **Description**: Checks if the application is ready to serve requests, including dependencies like the database and vector store.
*   **Response**: `{"status": "ready"}` with a `200 OK` status code if all dependencies are healthy. Returns `503 Service Unavailable` with details if any dependency fails.

### Example Health Check Implementation (in `backend/app/main.py` or similar)

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel

app = FastAPI()

class HealthStatus(BaseModel):
    status: str

@app.get("/health", response_model=HealthStatus)
async def health_check():
    return {"status": "ok"}

@app.get("/readiness", response_model=HealthStatus)
async def readiness_check():
    # Example: Check database connection
    try:
        # Replace with actual DB check logic (e.g., a simple query)
        # from your_db_service import check_db_connection
        # await check_db_connection()
        pass # Placeholder for actual DB check
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_503_SERVICE_UNAVAILABLE,
            detail=f"Database connection failed: {e}"
        )

    # Example: Check Qdrant connection
    try:
        # Replace with actual Qdrant check logic (e.g., check collection existence)
        # from your_qdrant_service import check_qdrant_connection
        # await check_qdrant_connection()
        pass # Placeholder for actual Qdrant check
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_503_SERVICE_UNAVAILABLE,
            detail=f"Qdrant connection failed: {e}"
        )

    return {"status": "ready"}

```
