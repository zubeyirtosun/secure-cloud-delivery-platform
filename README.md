# secure-cloud-delivery-platform

A small Python service used as the flagship project for a secure delivery pipeline. It starts with a FastAPI app, tests and a non-root container image. Later weeks add CI security checks, Kubernetes manifests and monitoring.

## Status

Week 6: small FastAPI service with `/health`, `/ready` and `/metrics`, pytest tests and a multi-stage, non-root Dockerfile.

> Work in progress. This repository is private until Week 12.

## Endpoints

| Path | Purpose | Response |
| :--- | :--- | :--- |
| `/health` | Liveness: the process is running | `200 {"status": "ok"}` |
| `/ready` | Readiness: the app finished startup and can serve traffic | `200 {"status": "ready"}` or `503 {"status": "not ready"}` |
| `/metrics` | Prometheus metrics in text format (includes `http_requests_total`) | `200` text/plain |

## Run locally

Requirements: Python 3.12.

```bash
python -m venv .venv
source .venv/Scripts/activate   # Git Bash on Windows
pip install -r requirements-dev.txt
uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000/docs` for the interactive API docs.

## Tests

```bash
pytest
```

## Run in Docker

```bash
docker build -t secure-cloud-delivery-platform:0.1.0 .
docker run --rm -p 8000:8000 secure-cloud-delivery-platform:0.1.0
```

The image uses two stages (dependencies are built in a builder stage) and runs as the non-root user `app`.

## Project layout

- `app/main.py`: FastAPI app, request counter middleware and the three endpoints.
- `tests/test_main.py`: pytest tests for the endpoints.
- `requirements.txt`: runtime packages. `requirements-dev.txt`: test packages.
- `Dockerfile`: multi-stage image, non-root user.
- `.dockerignore` / `.gitignore`: files kept out of the image and out of git.

## Cost

Everything runs locally (Python and Docker). There are no cloud resources and no cost.

## Next steps

- Week 7: CI pipeline with tests and security checks (Semgrep, Trivy, Gitleaks, OWASP ZAP).
- Week 9: Kubernetes manifests on `kind`.
