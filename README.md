# py-df-slim

FastAPI on **`python:3.12-slim`** (Debian, glibc) — own Dockerfile.

## Expected on deploy
**Trusted glibc base → builds and runs; OTel auto-instrumentation injection
applies (glibc trusted-source).** Should deploy and serve on `EXPOSE 8000`.

## Run
```bash
pip install -r requirements.txt
uvicorn main:app --port 8000
```
