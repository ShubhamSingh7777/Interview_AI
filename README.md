# AI Interview Platform

An end-to-end hiring platform where an AI agent screens candidates and then runs a live interview with them. Recruiters post jobs, candidates apply with a resume, and the system handles screening, interviewing and scoring before a human looks at the shortlist.

The project is split into three services:

| Repo | Stack | Role |
| --- | --- | --- |
| [Interview_AI_platform_frontend](https://github.com/ShubhamSingh7777/Interview_AI_platform_frontend) | Next.js 14, TypeScript, Tailwind | Candidate portal + admin dashboard |
| [Interview_AI_platform_backend](https://github.com/ShubhamSingh7777/Interview_AI_platform_backend) | NestJS, TypeORM, PostgreSQL, JWT | Core API, auth, jobs, applications, interview sessions |
| [Interview_AI_platform_ai_python](https://github.com/ShubhamSingh7777/Interview_AI_platform_ai_python) | FastAPI, LangGraph, Milvus, GPT-4o / Gemini | Resume screening pipeline + AI interviewer agent |

## Architecture

```mermaid
flowchart LR
    C[Candidate] --> FE[Next.js Frontend]
    A[Admin / Recruiter] --> FE
    FE -->|REST + JWT| BE[NestJS Backend]
    BE --> PG[(PostgreSQL)]
    BE -->|screen / interview| AI[FastAPI AI Service]
    AI -->|LangGraph pipeline| LLM[GPT-4o / Gemini]
    AI --> MV[(Milvus Vector DB)]
    AI -->|callback with score| BE
```

The backend owns all business data and is the only thing the frontend talks to. The Python service is stateless from the frontend's point of view: the backend calls it, and it reports results back through a signed callback.

## How a candidate moves through the system

```mermaid
sequenceDiagram
    participant C as Candidate
    participant BE as NestJS
    participant AI as Python AI
    C->>BE: Apply with resume
    BE->>AI: POST /api/screen-application
    AI->>AI: Parse resume (PDF/DOCX/OCR) → embed in Milvus → LLM evaluation
    AI-->>BE: PUT /applications/ai-callback/:id (score, summary, status)
    BE-->>C: Shortlisted → interview scheduled
    C->>BE: Start interview
    BE->>AI: POST /api/interview/start
    loop Each question
        C->>BE: Submit answer
        BE->>AI: POST /api/interview/answer
        AI-->>BE: Next question + per-answer score/feedback
    end
    AI-->>BE: Final score, category scores, strengths/gaps, report
    BE-->>C: Interview complete
```

## Key features

**AI screening (LangGraph, 6-node pipeline)**
- Multi-modal resume and GD-document parsing: text PDFs, scanned PDFs (OCR), DOCX and images
- Resume, job and document embeddings stored in Milvus (HNSW index, cosine similarity) for semantic matching
- LLM evaluation of resume vs. job description, combined into a weighted score:
  `LLM overall 50% + semantic similarity 30% + skill match 10% + experience match 10%`
- Automatic decision bands: shortlist (≥ 60), manual review (40–59), reject (< 40)

**AI interviewer**
- Question-by-question interview across categories, driven by the AI agent
- Each answer gets a score, feedback, strengths and gaps (stored for admins only, never sent to the candidate)
- Final report with overall score, recommendation, per-category scores, strong and weak areas
- Full transcript saved per session; one attempt per application is enforced

**Platform**
- JWT auth with candidate and admin roles
- Admin dashboard to manage jobs, applications and users, and review AI scores and interview reports
- Candidate side: browse jobs, apply, track application status, take the interview, notifications
- Swagger docs for the backend API

## Design decisions

- **Separate Python service for AI.** LangGraph, OCR and vector search live in Python where the ecosystem is strongest; the NestJS backend stays focused on auth, data and business rules.
- **Backend owns the session.** The interview session is created in PostgreSQL before the AI service is called, so a failure on the AI side is recorded and never leaves a half-created interview.
- **Async screening with callbacks.** Screening can take a while (OCR + LLM calls), so the backend returns immediately and the AI service posts the result back with a shared secret.
- **Admin-only evaluation data.** Per-answer scores and feedback are stored alongside the transcript but filtered out of the candidate view.

## Running locally

1. Start Milvus and the Python AI service: see the [AI service README](https://github.com/ShubhamSingh7777/Interview_AI_platform_ai_python) (runs on `:8000`)
2. Start PostgreSQL and the NestJS backend: see the [backend README](https://github.com/ShubhamSingh7777/Interview_AI_platform_backend) (runs on `:4000`, Swagger at `/api/docs`)
3. Start the frontend: see the [frontend README](https://github.com/ShubhamSingh7777/Interview_AI_platform_frontend) (runs on `:3000`)

## Author

Shubham Singh, AI Engineer
[LinkedIn](https://www.linkedin.com/in/shubham-singh-rathore-ai) · [GitHub](https://github.com/ShubhamSingh7777)
