# 🩺 MedInsight AI: Medical Report Analyzer

A multimodal RAG system that reads health reports (PDF, image or typed values), extracts biomarkers, classifies their severity, and explains the results in plain language with lifestyle recommendations, grounded in WHO, ADA, AHA and KDIGO guidelines.

> ⚠️ Educational project. Not a medical device and not medical advice.

---

## Problem

Lab reports are full of numbers that patients can't interpret. Generic LLMs may guess or hallucinate medical advice. MedInsight AI combines **rule-based severity checks** with **guideline-grounded retrieval**, so explanations are traceable to published sources.

## Architecture

```
PDF / Image / Manual text
          │
          ▼
┌────────────────────┐
│ FastAPI (main.py)  │  /analyze/upload   /analyze/manual
└─────────┬──────────┘
          ▼
┌────────────────────┐   Groq vision LLM extracts text/values
│ Biomarker          │
│ extraction         │
└─────────┬──────────┘
          ▼
┌────────────────────┐   rule-based: Normal / Borderline / High / Critical
│ Severity           │
│ classification     │
└─────────┬──────────┘
          ▼
┌────────────────────┐   ChromaDB retrieval over
│ Guideline RAG      │ ◄ WHO / ADA / AHA / KDIGO
└─────────┬──────────┘
          ▼
 LLM summary + lifestyle recommendations  ──►  Web UI (static/index.html)
```

## Features

| Feature | Details |
|---|---|
| Multimodal input | PDF, image, or manual text |
| Biomarker extraction | Pulls values and units from the report |
| Severity classification | Deterministic rules, not LLM guesses |
| Guideline RAG | ChromaDB over WHO, ADA, AHA and KDIGO |
| Explanations | Plain-language summary and lifestyle tips |
| Deployment | Docker-ready FastAPI service |

## Project Structure

```
medinsight-ai/
├── main.py                # FastAPI app and endpoints
├── rag/
│   ├── analyzer.py        # extraction, severity, LLM summary
│   └── knowledge_base.py  # guideline ingestion and retrieval
├── static/index.html      # web UI
├── Dockerfile
├── requirements.txt
└── .env.example
```

## API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/analyze/upload` | Analyze a PDF or image report |
| POST | `/analyze/manual` | Analyze typed values |
| GET | `/health` | Health check |
| GET | `/` | Web UI |

## Tech Stack

| Area | Tools |
|---|---|
| Backend | FastAPI, Python |
| LLM and vision | Groq API |
| Vector store | ChromaDB |
| Frontend | HTML, JavaScript |
| Packaging | Docker |

## How to Run

```bash
git clone https://github.com/kannappan1198-svg/medinsight-ai.git
cd medinsight-ai
pip install -r requirements.txt

cp .env.example .env          # Windows: copy .env.example .env
# add your GROQ_API_KEY in .env

uvicorn main:app --reload
```

Open `http://127.0.0.1:8000`.

**With Docker:**

```bash
docker build -t medinsight-ai .
docker run -p 8000:8000 --env-file .env medinsight-ai
```

## Roadmap

- Gender-specific reference ranges
- Action-execution layer (AWS Lambda and API Gateway)
- AWS Bedrock Agents integration

## Author

**Kanna**, M.Tech AI & Data Science, SRMIST
[GitHub](https://github.com/kannappan1198-svg)
