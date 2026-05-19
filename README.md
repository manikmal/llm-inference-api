# LLM Inference API

A production-style LLM inference API supporting multi-model routing and concurrent request handling.

## Stack

- **API**: FastAPI + Uvicorn
- **Containerisation**: Docker + Kubernetes (AWS EKS)
- **Infrastructure**: AWS EC2, ALB, IAM
- **LLM provider**: OpenAI API (with per-model fallback routing)

## Features

- Multi-model routing — route requests to different models based on task type
- Structured request/response schemas with Pydantic
- Rate limiting and per-model fallback handling
- Concurrent request support via async FastAPI endpoints
- Health check and metrics endpoints

## Architecture

```
Client → ALB → FastAPI (EC2/EKS) → OpenAI API
                    ↓
              Rate limiter + Router
                    ↓
           Model A / Model B / Fallback
```

## Setup

```bash
docker build -t llm-inference-api .
docker run -p 8000:8000 -e OPENAI_API_KEY=... llm-inference-api
```

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/v1/complete` | Text completion with model routing |
| GET | `/v1/models` | List available models |
| GET | `/health` | Service health check |

## Deployment

```bash
# Build and push image
docker build -t llm-inference-api .
docker tag llm-inference-api <ecr-repo>/llm-inference-api:latest
docker push <ecr-repo>/llm-inference-api:latest

# Deploy to Kubernetes
kubectl apply -f k8s/
```
