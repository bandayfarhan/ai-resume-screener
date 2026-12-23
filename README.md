# AI Resume Screener & JD Matcher

Screens a resume against a job description and returns a structured JSON scorecard: fit score, matched skills, missing skills, strengths, gaps, and a hiring recommendation.

## How it works

1. **Extract** — resume PDF text is extracted with PyMuPDF.
2. **Chunk** — text is split into overlapping chunks (500 characters, 50 overlap).
3. **Embed & index** — chunks are embedded with Gemini embeddings and indexed in an in-memory FAISS vector store.
4. **Retrieve** — the job description is used as the query to retrieve the most relevant resume chunks.
5. **Score** — Gemini evaluates the retrieved evidence against the JD and returns a structured JSON scorecard.

## API

Flask REST API:

- `GET /health` — health check
- `POST /screen` — JSON body with resume text + job description
- `POST /screen-pdf` — multipart PDF upload + job description

## Tech stack

Python · Flask · FAISS · Gemini (embeddings + LLM) · PyMuPDF · LangChain text splitting

## Setup

```bash
pip install -r requirements.txt
```

Set your Gemini API key in the notebook configuration, then run the notebook cells to start the API and UI.

## Limitations

- The fit score is LLM-judged from retrieved evidence, not a calibrated probability.
- The FAISS index is rebuilt per request (fine for single-resume screening; a persistent index is the production step).
- Scanned/image-only PDFs need OCR, which is not included yet.
