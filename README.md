# rAIdoc

**Version:** 1.3 · **Status:** backend skeleton done, collecting vision data

rAIdoc is an AI-powered two-wheeler inspection and diagnostic assistant. It combines computer vision, Retrieval-Augmented Generation (RAG) and a Large Language Model (LLM) to give grounded, cited guidance about a motorcycle's condition.

> **Disclaimer:** rAIdoc is an inspection aid, not a replacement for a professional mechanic. It never presents an AI prediction as a confirmed diagnosis.

## Features

1. **Inspect (image):** upload a photo of a part. A vision model flags a possible defect, RAG retrieves the relevant documentation, and the LLM writes a report with sources, confidence and warnings.
2. **Ask (text):** choose a bike model and describe a symptom. The system looks up model-specific known issues and maintenance documents, then lists possible causes, what to check first, and what is safety-critical.

### What makes it different from a general chatbot

- Answers are grounded in a curated knowledge base, with source and page references, and say "insufficient information" when the documents do not cover a question.
- Behaviour is measured: precision, recall and confusion matrix for vision, retrieval and groundedness checks for RAG, and a comparison against a general multimodal model on the same test inputs.
- Output is structured and consistent. Blurry or out-of-scope images are rejected instead of guessed at.
- Can run locally with an Ollama model, so images do not leave the machine.

## Scope (v1.3)

| Area | Included |
|---|---|
| Image inspection | **Tyre** defects (cracks and related damage, depending on the dataset) and **rust/corrosion on metal parts** (chain, exhaust, rims and similar), with severity levels |
| Bike models (`/ask`) | Hero Splendor, Bajaj Pulsar, Royal Enfield Classic 350, Royal Enfield Classic 650 (Classic 650 added last; exact variants pinned in `docs/DECISIONS.md`) |
| Knowledge base | Official owner's manuals and service schedules, plus hand-written model-specific issue entries tagged by evidence type |

Chain wear (elongation) and brake wear cannot be judged reliably from a photo, so they are handled through the knowledge base and `/ask` using the measurement procedures in the manuals.

Out of scope: scooters, accounts, payments, marketplace, autonomous agents.

## Tech stack

Python 3.11+, FastAPI, Pydantic v2, PyTorch/torchvision, Sentence Transformers, ChromaDB, Ollama (via an OpenAI-compatible client), React (Vite), pytest, uv.

The RAG pipeline is plain, modular Python (no LangChain for now).

## Getting started

```bash
git clone <repo-url>
cd rAIdoc/backend
uv venv
.venv\Scripts\Activate.ps1        # Windows PowerShell
uv pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open `http://localhost:8000/health` and `http://localhost:8000/docs`. If port 8000 is unavailable, add `--port 8080`.

Copy `backend/.env.example` to `backend/.env` and fill in values. Never commit `.env`.

## Project structure

```text
rAIdoc/
├── .github/copilot-instructions.md
├── backend/
│   ├── app/            # main.py, config.py, routes/, vision/, rag/, schemas/, services/
│   ├── knowledge_base/ # documents/ (manuals, local only) and models/ (YAML issue entries)
│   ├── tests/
│   ├── requirements.txt
│   └── .env.example
├── data/               # vision datasets (git-ignored)
├── frontend/
├── notebooks/          # vision experiments
└── docs/               # PROJECT_BLUEPRINT.md, DECISIONS.md, DATASETS.md, CHANGELOG.md
```

## Data and sources

- **Vision datasets** are downloaded locally into `data/` and are not committed. Names, links, licences and counts are recorded in `docs/DATASETS.md`. Datasets released under CC BY 4.0 require attribution, which is listed there.
- **Manuals** are copyrighted by their manufacturers. They are used locally and are not committed. `backend/knowledge_base/sources.yaml` lists each document (title, URL, part number, date, variant) so it can be downloaded again.
- Owner-reported issues are summarised by hand and tagged as lower-confidence. Reviews and forums are not scraped.

## Roadmap

- [x] Repository, blueprint, Copilot instructions, backend skeleton and `/health`
- [ ] Gather vision data (tyre, rust on metal parts) and a self-collected test set of real bike parts
- [ ] Vision baseline notebook with held-out metrics
- [ ] Pydantic schemas for `/inspect` and `/ask`
- [ ] Knowledge base: manuals, `sources.yaml`, model-specific YAML entries
- [ ] RAG pipeline (extraction, chunking, embeddings, ChromaDB, retrieval)
- [ ] LLM client (Ollama) and grounded prompts
- [ ] `/inspect` and `/ask` endpoints
- [ ] React frontend
- [ ] Evaluation and comparison with a general multimodal model
- [ ] Final README results, limitations and future work

## Known limitations

- Generic rust datasets may transfer imperfectly to motorcycle parts; this is measured on a self-collected test set.
- The Classic 650 is a recent model with limited long-term issue history.
- Small local LLMs follow instructions less reliably than hosted models; outputs are schema-validated.

## Documentation

- Design and roadmap: `docs/PROJECT_BLUEPRINT.md`
- Decisions: `docs/DECISIONS.md`
- Datasets and licences: `docs/DATASETS.md`
- Changes: `docs/CHANGELOG.md`
