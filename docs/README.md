# CampusMind Documentation

> **CampusMind v2.0** — AI-powered campus assistant for NIT Silchar students.
> Built on FastAPI + React + Supabase (pgvector) + Groq LLM + Gemini Embeddings.

---

## Documentation Index

| File | Description |
|------|-------------|
| [01_project_overview.md](./01_project_overview.md) | Architecture, tech stack, high-level design |
| [02_backend_core.md](./02_backend_core.md) | Core utilities: config, security, key pool, exceptions, logger |
| [03_rag_pipeline.md](./03_rag_pipeline.md) | Full RAG retrieval and answer generation pipeline |
| [04_chat_pipeline.md](./04_chat_pipeline.md) | Chat session management and streaming SSE flow |
| [05_complaint_pipeline.md](./05_complaint_pipeline.md) | Complaint detection, dialogue, ingestion and staff dispatch |
| [06_notice_pipeline.md](./06_notice_pipeline.md) | PDF ingestion, notice broadcast and notification dispatch |
| [07_auth_pipeline.md](./07_auth_pipeline.md) | Student authentication: signup, login, password reset |
| [08_memory_service.md](./08_memory_service.md) | Student profile memory and conversation compression |
| [09_telegram_bots.md](./09_telegram_bots.md) | Student Telegram bot and Staff bot pipelines |
| [10_repositories.md](./10_repositories.md) | All DB repository functions: Supabase table interactions |
| [11_frontend.md](./11_frontend.md) | Frontend architecture, pages, components, hooks, API layer |
| [12_api_reference.md](./12_api_reference.md) | Complete REST API endpoint reference |
| [13_database_schema.md](./13_database_schema.md) | Supabase table schemas and relationships |
| [14_tech_stack_interview_questions.md](./14_tech_stack_interview_questions.md) | Tech stack interview Q&A: architectural choices & alternatives |

---

## Quick Start

```bash
# Backend
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

# Frontend
cd frontend
npm install
npm run dev
```

### Required Environment Variables (backend/.env)

| Variable | Purpose |
|----------|---------|
| SUPABASE_URL | Supabase project URL |
| SUPABASE_SERVICE_KEY | Service-role key for DB operations |
| GROQ_API_KEY | Primary Groq LLM key |
| GROQ_MODEL | LLM model (e.g. llama-3.3-70b-versatile) |
| GOOGLE_API_KEY | Primary Gemini embedding key |
| ADMIN_USERNAME | Admin panel login |
| ADMIN_SECRET | Admin panel password |
| FRONTEND_URL | Production frontend URL (for CORS and redirects) |
| TELEGRAM_BOT_TOKEN | Student Telegram bot token (optional) |
| STAFF_BOT_TOKEN | Staff Telegram bot token (optional) |

### Optional Multi-Key Rotation

```
GROQ_API_KEYS=key1,key2,key3
GOOGLE_API_KEYS=key1,key2,key3
```
