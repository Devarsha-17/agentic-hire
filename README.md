# AgenticHire — Agentic AI Recruitment Platform

AgenticHire is an AI-powered recruitment and candidate screening platform that automates early-stage hiring using NLP, embeddings, vector search, Retrieval-Augmented Generation (RAG), LLMs, and LangGraph multi-agent workflows. Rather than relying solely on keyword matching, AgenticHire evaluates semantic relationships between job requirements and candidate resumes, calculates suitability scores, identifies strengths and skill gaps, generates interview questions, and supports Human-in-the-Loop recruiter approval.

## Workflow

Recruiter creates Job -> Candidates apply -> Resume Parsing -> Candidate Information Extraction -> Embeddings -> Vector Database (Qdrant) -> AI Matching -> Candidate Scoring & Ranking -> AI Recommendation -> Recruiter Approval -> Interview Question Generation -> Email / Next Step

## Key Features

- Recruiter authentication and dashboard
- Job creation and management (`POST /api/jobs/`, `GET /api/jobs/`)
- Public candidate application flow and PDF resume upload & parsing (`POST /api/candidates/upload-resume`, `POST /api/candidates/`)
- Semantic embeddings (`openai/text-embedding-3-small`) and local Qdrant vector storage (`candidates` and `jobs` collections)
- LangGraph multi-agent workflow (`job_analyzer.py`, `resume_evaluator.py`, `recommendation.py`, `graph.py`) with LLM reasoning (`openai/gpt-4o-mini`)
- Suitability scores, candidate ranking, explainable reasoning, strengths, and missing-skill identification
- Automated technical interview question generation (`POST /api/interviews/generate-questions`)
- Human-in-the-Loop shortlisting/status tracking (`PATCH /api/candidates/{id}/status`) and candidate notifications (`POST /api/interviews/notify`)

## Tech Stack

- **Backend:** Python, FastAPI, LangGraph, LangChain, Qdrant, `pypdf`, Pydantic V2, OpenRouter / OpenAI API
- **Frontend:** Next.js (App Router), React, TypeScript / JavaScript, Tailwind CSS

## Project Structure

```text
agentic-hire/
├── backend/
│   ├── api/
│   │   └── endpoints/
│   │       ├── jobs.py
│   │       ├── candidates.py
│   │       ├── matching.py
│   │       └── interviews.py
│   ├── core/
│   │   ├── config.py
│   │   └── security.py
│   ├── services/
│   │   ├── embeddings.py
│   │   ├── vector_db.py
│   │   └── parser.py
│   ├── agents/
│   │   ├── graph.py
│   │   ├── job_analyzer.py
│   │   ├── resume_evaluator.py
│   │   └── recommendation.py
│   ├── models/
│   │   └── schemas.py
│   ├── qdrant_storage/
│   ├── venv/
│   ├── main.py
│   ├── requirements.txt
│   └── .env
├── frontend/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── jobs/
│   │   │   └── page.tsx
│   │   ├── candidates/
│   │   │   └── page.tsx
│   │   ├── matching/
│   │   │   └── page.tsx
│   │   └── interviews/
│   │       └── page.tsx
│   ├── components/
│   │   └── Navbar.tsx
│   └── package.json
├── .gitignore
└── README.md
