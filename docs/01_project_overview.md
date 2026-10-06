# CampusMind — Project Overview

## What is CampusMind?

CampusMind is an AI-powered institutional assistant for NIT Silchar students. It combines a Retrieval-Augmented Generation (RAG) chatbot with a smart complaint management system, an admin notice broadcast platform, and a Telegram bot integration.

---

## High-Level Architecture

```
                           ┌─────────────────────────────────────┐
                           │           FRONTEND (React/Vite)      │
                           │  AuthPage | ChatPage | AdminPage      │
                           └─────────────┬───────────────────────┘
                                         │ HTTP / SSE
                           ┌─────────────▼───────────────────────┐
                           │         BACKEND (FastAPI)            │
                           │  /api/auth   /api/chat/stream        │
                           │  /api/complaints  /api/notifications  │
                           │  /api/admin/upload  /api/admin/notices│
                           └─────┬──────────────────┬────────────┘
                                 │                  │
               ┌─────────────────▼──┐    ┌──────────▼──────────────┐
               │  Supabase Database  │    │  External AI APIs        │
               │  - profiles         │    │  - Groq (LLM)            │
               │  - chats/messages   │    │  - Gemini (Embeddings)   │
               │  - documents        │    └─────────────────────────┘
               │  - complaints       │
               │  - notices          │    ┌─────────────────────────┐
               │  - user_notifs      │    │  Telegram Bot API        │
               │  - bot_sessions     │    │  - Student Bot           │
               │  - knowledge_gaps   │    │  - Staff Bot             │
               └────────────────────┘    └─────────────────────────┘
```

---

## Technology Stack

### Backend
| Component | Technology |
|-----------|-----------|
| Framework | FastAPI (Python 3.11+) |
| Server | Uvicorn (ASGI) |
| Database | Supabase (PostgreSQL + pgvector) |
| Vector Search | pgvector hybrid_search (semantic + FTS) |
| Embeddings | Google Gemini Embedding-2 (1536-dim) |
| LLM | Groq API (llama-3.3-70b-versatile) |
| Auth | Supabase Auth (JWT Bearer) |
| Config | pydantic-settings (from .env) |
| HTTP Client | httpx (async) |
| PDF Parsing | pdfplumber + PyPDF2 |
| Streaming | Server-Sent Events (SSE) |
| Bots | Telegram Bot API (webhook-based) |

### Frontend
| Component | Technology |
|-----------|-----------|
| Framework | React 18 + Vite |
| Routing | react-router-dom v6 |
| Notifications | sonner (toast) |
| HTTP | Native fetch (custom client wrapper) |
| Streaming | EventSource / fetch SSE reader |
| Styling | Custom CSS (styles/ directory) |

### Infrastructure
| Component | Technology |
|-----------|-----------|
| Deployment | Render (backend) + Vercel (frontend) |
| Storage | Supabase Cloud Storage (PDFs) |
| DB | Supabase (PostgreSQL, pgvector extension) |

---

## Directory Structure

```
CampusMind/
├── backend/
│   ├── main.py                        # FastAPI app entry point
│   ├── requirements.txt
│   ├── scripts/
│   │   └── ingest.py                  # CLI: batch ingest PDFs
│   └── app/
│       ├── core/
│       │   ├── config.py              # Settings (pydantic-settings)
│       │   ├── deps.py                # Shared FastAPI dependencies
│       │   ├── exceptions.py          # Domain exception classes + handlers
│       │   ├── key_pool.py            # Multi-key failover pool (Gemini + Groq)
│       │   ├── logger.py              # Centralized logger
│       │   └── security.py            # JWT validation + admin auth
│       ├── db/
│       │   └── supabase.py            # Supabase client singleton
│       ├── repositories/
│       │   ├── chat_repository.py     # chats + messages table
│       │   ├── complaint_repository.py # complaints + votes + hostels
│       │   ├── document_repository.py  # documents (pgvector) table
│       │   ├── knowledge_gap_repository.py # knowledge_gaps table
│       │   ├── notice_repository.py   # notices + user_notifications
│       │   └── user_repository.py     # profiles table + telegram linking
│       ├── routers/
│       │   ├── auth.py                # /api/auth/*
│       │   ├── chat.py                # /api/chat/*, /api/chats/*
│       │   ├── complaints.py          # /api/complaints/*
│       │   ├── notices.py             # /api/admin/*, /api/notifications/*
│       │   └── webhooks.py            # /webhook/telegram + /webhook/staff
│       ├── schemas/
│       │   ├── auth.py                # Pydantic request/response models (auth)
│       │   ├── chat.py                # QueryRequest model
│       │   ├── complaint.py           # Complaint schemas
│       │   └── notice.py              # NoticeRequest model
│       └── services/
│           ├── auth_service.py        # Auth business logic
│           ├── chat_service.py        # Chat pipeline orchestrator
│           ├── complaint_agent.py     # 4-stage complaint funnel
│           ├── complaint_dialogue_agent.py # Multi-turn complaint intake
│           ├── complaint_service.py   # Complaint CRUD service
│           ├── memory_service.py      # Student memory + chat compression
│           ├── notice_agent.py        # 3-stage notice agent (classify/extract/dispatch)
│           ├── notice_service.py      # PDF + text notice workflows
│           ├── pdf_processor.py       # PDF parsing into chunks
│           ├── rag_service.py         # Hybrid RAG retrieval + LLM answer
│           ├── staff_bot.py           # Staff Telegram bot
│           └── telegram_bot.py        # Student Telegram bot
├── frontend/
│   ├── index.html
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx                    # Router + AuthProvider root
│       ├── main.jsx                   # ReactDOM.createRoot
│       ├── api/
│       │   ├── client.js              # Base fetch + SSE client
│       │   ├── auth.js                # Auth API functions
│       │   ├── chat.js                # Chat API functions
│       │   ├── complaints.js          # Complaint API functions
│       │   └── notices.js             # Notifications API functions
│       ├── components/
│       │   ├── admin/
│       │   │   ├── ComplaintManagement.jsx
│       │   │   ├── DocumentIngestion.jsx
│       │   │   ├── KnowledgeInsights.jsx
│       │   │   └── NoticeBroadcast.jsx
│       │   ├── auth/
│       │   │   ├── AdminLogin.jsx
│       │   │   └── Auth.jsx
│       │   ├── chat/
│       │   │   ├── ComplaintBanner.jsx
│       │   │   ├── MessageList.jsx
│       │   │   ├── MyComplaintsModal.jsx
│       │   │   ├── NotificationDrawer.jsx
│       │   │   └── Sidebar.jsx
│       │   └── ui/
│       │       ├── Button.jsx
│       │       ├── ConfirmDialog.jsx
│       │       ├── Dialog.jsx
│       │       ├── Dropdown.jsx
│       │       ├── Loader.jsx
│       │       ├── Skeleton.jsx
│       │       └── Toast.jsx
│       ├── hooks/
│       │   ├── useAdminComplaints.js
│       │   ├── useAuth.jsx
│       │   ├── useChat.js
│       │   ├── useComplaints.js
│       │   └── useNotifications.js
│       ├── pages/
│       │   ├── AdminLoginPage.jsx
│       │   ├── AdminPage.jsx
│       │   ├── AuthPage.jsx
│       │   └── ChatPage.jsx
│       └── styles/
│           ├── admin.css
│           ├── auth.css
│           ├── chat.css
│           └── variables.css
└── data/
    └── pdfs/                          # Local cache for parsed PDFs
```

---

## Core User Flows

### Student Flow
1. Register / Login at `/auth`
2. Land on Chat page `/`
3. Ask campus questions → RAG pipeline answers
4. Report a problem → Complaint intake dialogue triggers
5. View notifications (bell icon in sidebar)
6. Track complaints (sidebar)

### Admin Flow
1. Login at `/admin/login`
2. Upload PDFs (auto-ingested into RAG + notifications sent)
3. Broadcast text notices
4. Manage complaints (view, update status, filter)
5. View knowledge gaps (unanswered student questions)
6. Approve gaps to inject FAQs into RAG

---

## Key Design Principles

| Principle | Implementation |
|-----------|---------------|
| Scope restriction | System prompt blocks all non-campus questions |
| Anti-hallucination | Grounding rules: never invent procedures, only cite retrieved docs |
| Multi-key resilience | GeminiKeyPool and GroqKeyPool auto-rotate on 429/401 |
| Streaming first | /api/chat/stream SSE for real-time UX, /api/chat JSON fallback |
| Complaint-aware routing | Complaint detection fires BEFORE RAG to avoid mixed messages |
| Memory persistence | Student profile facts saved across sessions (programs, hostel, etc.) |
| Targeted notifications | Scholar ID regex extraction routes PDFs to specific students |
