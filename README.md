# Agentic Portfolio Risk Advisor
https://risk-advisor-web-266811956116.us-central1.run.app/
> Multi-agent LLM system for real-time NSE/BSE portfolio risk analysis

[![CI](https://github.com/yourusername/portfolio-risk-advisor/actions/workflows/ci.yml/badge.svg)](https://github.com/yourusername/portfolio-risk-advisor/actions)
[![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-green.svg)](https://fastapi.tiangolo.com)
[![LangChain](https://img.shields.io/badge/LangChain-0.3-orange.svg)](https://langchain.com)

## Architecture

```
User (Streamlit UI)
    ↓
FastAPI Orchestration Layer
    ↓
Orchestrator Agent (LangChain + Gemini 1.5 Flash)
    ↓ delegates to
┌───────────────┬──────────────────┬────────────────┬──────────────┐
│  Price Agent  │  Risk Agent      │  News Agent    │ Memory Agent │
│  yfinance     │  VaR·Sharpe·Beta │  Pinecone RAG  │  SQLite      │
│  Live prices  │  vs NIFTY 50     │  NewsAPI       │  History     │
└───────────────┴──────────────────┴────────────────┴──────────────┘
```

## Features

- **Real-time NSE prices** via yfinance — live OHLCV, auto .NS suffix
- **Quantitative risk** — Historical VaR (95%), Sharpe ratio, Beta vs NIFTY 50
- **RAG news intelligence** — Pinecone vector search, source-cited summaries
- **LLM synthesis** — Gemini 1.5 Flash at temperature=0, structured Pydantic output
- **Conversation memory** — SQLite-backed session history
- **Production UI** — Dark theme Streamlit dashboard with Plotly charts
- **Model-agnostic** — swap Gemini → Claude Haiku → Ollama in one env var

## Stack

| Layer | Technology |
|-------|-----------|
| LLM | Gemini 1.5 Flash (free) / Claude Haiku 4.5 |
| Orchestration | LangChain AgentExecutor |
| Embeddings | BAAI/bge-small-en-v1.5 (local, free) |
| Vector DB | Pinecone (free tier) |
| API | FastAPI + Uvicorn |
| UI | Streamlit + Plotly |
| Data | yfinance + NewsAPI |
| Memory | SQLite via LangChain |

## Setup

python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure environment
```bash
cp .env.example .env
# Fill in: GOOGLE_API_KEY, PINECONE_API_KEY, NEWS_API_KEY
```

### 3. Create Pinecone index
- Name: `portfolio-news` · Dimensions: `384` · Metric: `cosine`

### 4. Run tests
```bash
pytest tests/test_risk_agent.py -v
```


## Deployment: Google Cloud Run (manual)

This repository contains the FastAPI backend. The Next.js frontend is maintained
and deployed separately from the `risk-advisor-web` repository. Deployments are
manual; GitHub Actions runs CI checks but does not deploy this service.

### Prerequisites

- Google Cloud project with billing enabled
- Google Cloud CLI (`gcloud`) authenticated
- Cloud Run, Cloud Build, Artifact Registry, and Secret Manager APIs enabled
- Docker Artifact Registry repository created in the deployment region
- Secret Manager secrets `google-api-key` and `pinecone-api-key`
- Runtime service account with Secret Manager accessor permission on those secrets

Never commit API keys, `.env` files, or service-account key files.

### Build and push the backend image

Run these commands from the repository root in Cloud Shell:

```bash
PROJECT_ID="YOUR_PROJECT_ID"
REGION="us-central1"
REPOSITORY="YOUR_ARTIFACT_REGISTRY_REPOSITORY"
IMAGE="${REGION}-docker.pkg.dev/${PROJECT_ID}/${REPOSITORY}/risk-advisor-api:v1"

gcloud builds submit \
  --project="$PROJECT_ID" \
  --region="$REGION" \
  --tag="$IMAGE" \
  .
