# 🩺 MedScan AI — Multimodal Medical Report Analyzer

> Upload a medical report (PDF/image/text) → Get a plain-English health summary + personalized exercise & lifestyle plan powered by Groq Vision LLM + RAG.

---

## 🏗️ Architecture

```
Input (PDF / Image / Manual Text)
        ↓
┌─────────────────────────────────┐
│  Vision LLM (llama-3.2-11b)     │  ← Reads scanned images, PDFs
│  Text LLM  (llama-3.3-70b)      │  ← Extracts & parses biomarkers
└──────────────┬──────────────────┘
               ↓
      Structured Biomarkers JSON
   {glucose, bp, cholesterol, ...}
               ↓
┌─────────────────────────────────┐
│  RAG Engine (ChromaDB)          │  ← WHO/ADA/AHA guidelines
│  Severity Classifier            │  ← Normal/Warning/Danger
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│  Summary + Exercise Plan LLM    │  ← Personalized recommendations
└──────────────┬──────────────────┘
               ↓
     FastAPI + HTML Frontend
  [Dashboard] [Exercise Plan] [Tips]
```

## 📁 Project Structure

```
medical-report-analyzer/
├── main.py                  # FastAPI app + endpoints
├── requirements.txt
├── .env.example
├── rag/
│   ├── __init__.py
│   ├── knowledge_base.py    # ChromaDB builder + retriever
│   └── analyzer.py          # Full pipeline
├── static/
│   └── index.html           # Frontend UI
├── chroma_db/               # Auto-created on first run
└── uploads/                 # Temp uploads (auto-cleaned)
```

## ⚡ Setup & Run

### 1. Clone & install dependencies
```bash
cd medical-report-analyzer
pip install -r requirements.txt
```

### 2. Set your Groq API key
```bash
cp .env.example .env
# Edit .env and paste your GROQ_API_KEY
# Get free key at: https://console.groq.com
```

### 3. Run the server
```bash
uvicorn main:app --reload --port 8000
```

### 4. Open in browser
```
http://localhost:8000
```

---

## 🧪 Test Without a Real Report

In the **"Enter Values Manually"** tab, paste:

```
Patient: Priya Sharma, Age 42, Female
Fasting Glucose: 138 mg/dL
Blood Pressure: 135/88 mmHg
Total Cholesterol: 228 mg/dL
LDL: 152 mg/dL
HDL: 44 mg/dL
Triglycerides: 192 mg/dL
Hemoglobin: 11.4 g/dL
Creatinine: 0.9 mg/dL
BMI: 28.2
```

---

## 🔑 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Frontend UI |
| GET | `/health` | Health check |
| POST | `/analyze/upload` | Upload PDF or image |
| POST | `/analyze/manual` | Manual text/values |

---

## 🚀 Deploy to Hugging Face Spaces (Free)

1. Create a new Space → SDK: Docker
2. Push this project folder
3. Add `GROQ_API_KEY` in Space Secrets
4. Add `Dockerfile`:

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 7860
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "7860"]
```

---

## 🤝 Models Used

| Task | Model | Provider |
|------|-------|----------|
| Vision OCR | `llama-3.2-11b-vision-preview` | Groq (free) |
| Text extraction | `llama-3.3-70b-versatile` | Groq (free) |
| Summary + Plan | `llama-3.3-70b-versatile` | Groq (free) |
| Embeddings | `all-MiniLM-L6-v2` | HuggingFace (local) |
| Vector Store | ChromaDB | Local |

## 📚 Knowledge Base Sources (RAG)
- ADA 2024 Diabetes Guidelines
- AHA/ACC 2023 Blood Pressure Guidelines  
- ACC/AHA 2023 Cholesterol Guidelines
- WHO BMI & Anemia Guidelines
- KDIGO 2023 Kidney Function Guidelines
- WHO Physical Activity Guidelines 2023
