# CampusMind — Tech Stack Interview Questions & Answers

A simple, direct guide to the architectural choices and "Why this? Why not that?" questions commonly asked in technical interviews for **CampusMind**.

---

## 1. Backend: FastAPI vs Others

### Q1: Why did you choose FastAPI over Flask or Django?
* **Why FastAPI:**
  * **Asynchronous performance (`async/await`):** FastAPI is built on Starlette and ASGI (Uvicorn), making it non-blocking. RAG pipelines spend most of their time waiting on external I/O (LLM generation, vector search, Supabase queries). FastAPI handles hundreds of concurrent I/O requests with minimal memory.
  * **Built-in data validation (Pydantic):** Request bodies and responses are validated automatically with strict Python type hints, cutting down boilerplate code.
  * **Automatic interactive docs:** Generates `/docs` (Swagger UI) and `/redoc` out of the box.
  * **Native Python AI ecosystem:** Direct compatibility with Python AI/ML libraries, embeddings, and PDF processors.
* **Why not Flask?**
  * Flask is traditionally WSGI (synchronous). Adding async and modern request validation requires extra third-party extensions.
* **Why not Django?**
  * Django is a heavy "batteries-included" framework (ORM, admin, template engine). Since Supabase already handles the database and auth, Django would add unnecessary complexity and bloat.

### Q2: Why Python backend instead of Node.js / Express?
* While Node.js has great async I/O, Python is the industry standard for Generative AI, RAG, and document processing (`pdfplumber`, embedding libraries, text chunking). Python allowed seamless integration between AI logic and backend APIs in a single codebase.

---

## 2. LLM Inference: Groq + Llama 3 vs OpenAI

### Q3: Why did you choose Groq (Llama 3.3 70B) over OpenAI (GPT-4o)?
* **Why Groq:**
  * **Incredible inference speed:** Groq runs on custom LPUs (Language Processing Units), delivering **300+ tokens/second** and sub-second Time-to-First-Token (TTFT). For a live student chat assistant, instant streaming is crucial for good user experience.
  * **Cost & accessibility:** Groq offers generous free/low-cost tiers for open-weight models, making it feasible for university projects without high cloud bills.
  * **High intelligence:** Llama 3.3 70B matches or rivals top proprietary models for question-answering, complaint classification, and summarization tasks.
* **Why not OpenAI (GPT-4o)?**
  * Higher API costs per token, stricter rate limits on free credits, and slower token streaming latency compared to Groq's LPUs.

### Q4: Why not run an LLM locally (e.g., Ollama / vLLM)?
* Running a 70B parameter model locally requires expensive enterprise GPUs (A100/H100 or 40+ GB VRAM).
* CampusMind backend is hosted on lightweight cloud infrastructure (Render free/starter tier), so offloading inference to Groq's cloud API keeps hosting costs at zero.

---

## 3. Vector Database & Search: Supabase (pgvector) vs Dedicated Vector DBs

### Q5: Why Supabase (pgvector) instead of Pinecone, Milvus, or Chroma?
* **Why Supabase pgvector:**
  * **Single Unified Database:** CampusMind stores relational data (users, complaints, upvotes, notices) and vector embeddings in the **same PostgreSQL database**.
  * **No synchronization headaches:** In multi-database setups (e.g., Postgres + Pinecone), keeping metadata in sync between two databases during updates/deletes is error-prone.
  * **Hybrid Search in SQL:** Supabase can combine vector cosine similarity (`<=>`) with PostgreSQL full-text search (`tsvector` / `websearch_to_tsquery`) in a single SQL function (`hybrid_search`).
  * **ACID compliance & joins:** You can easily join vector chunks with document metadata (notice date, department, uploader) directly in SQL.
* **Why not Pinecone / Chroma?**
  * Pinecone is a standalone managed vector DB with its own cost and quota constraints.
  * Chroma is great for local prototyping, but scaling in production requires self-hosting or another service.

---

## 4. Database: PostgreSQL (Supabase) vs MongoDB (NoSQL)

### Q6: Why relational PostgreSQL instead of MongoDB?
* **Why PostgreSQL / Supabase:**
  * **Relational integrity:** CampusMind data is inherently relational: a **Student** has multiple **Complaints**, complaints have **Upvotes** (unique per student), and **Notices** link to **Departments**. Foreign keys prevent orphan records.
  * **Row-Level Security (RLS):** Supabase allows securing rows at the database level based on JWT user claims.
  * **Extensions:** PostgreSQL has `pgvector` for AI vectors and `pg_trgm` for fuzzy text search.
* **Why not MongoDB?**
  * MongoDB is document-based and doesn't enforce strict foreign key constraints out of the box, making relational data like upvotes, role permissions, and complaint tracking harder to maintain consistently.

---

## 5. Streaming Protocol: Server-Sent Events (SSE) vs WebSockets

### Q7: Why Server-Sent Events (SSE) instead of WebSockets for AI chat?
* **Why SSE (`/api/chat/stream`):**
  * **Unidirectional fit:** AI chat responses only flow in one direction after the user asks a question: **Server → Client**.
  * **Runs over standard HTTP:** SSE works over standard HTTP/1.1 or HTTP/2, passing easily through firewalls, load balancers, and corporate/campus proxies without special protocol upgrades.
  * **Built-in reconnection:** Browsers support automatic reconnection for SSE.
  * **Simpler implementation:** No need to manage complex connection state machines, heartbeats, or socket rooms.
* **Why not WebSockets?**
  * WebSockets are bidirectional (full-duplex), which is necessary for multiplayer games or real-time collaborative editing. For LLM token streaming, it is unnecessary overhead.

---

## 6. Embeddings: Google Gemini Embeddings vs Local Sentence Transformers

### Q8: Why Google Gemini Embedding API instead of local HuggingFace models?
* **Why Gemini Embeddings:**
  * **High semantic quality:** State-of-the-art 1536/768-dimensional embeddings trained on massive multilingual data.
  * **Zero server memory overhead:** Running local sentence-transformers (e.g., `all-MiniLM-L6-v2` or `BGE`) inside the FastAPI container consumes hundreds of MBs of RAM and slows down startup on free cloud instances (Render 512MB RAM limit).
  * **Generous free API limits:** Quick API calls without GPU dependencies on the server.

---

## 7. Reliability: Multi-Key Rotation Pool (`key_pool.py`)

### Q9: Why did you implement a multi-key rotation pool?
* **The Problem:** Free-tier AI APIs (Groq, Gemini) have rate limits (e.g., requests per minute or daily token limits). If many students ask questions at once, the API returns `429 Too Many Requests`.
* **The Solution:** A custom Key Pool rotates across multiple API keys in round-robin fashion and automatically switches to the next available healthy key if one hits a rate limit or error, ensuring high availability with zero downtime.

---

## 8. Frontend: React 18 + Vite vs Next.js vs Vanilla JS

### Q10: Why React 18 with Vite instead of Next.js?
* **Why React + Vite:**
  * **Single Page App (SPA) simplicity:** CampusMind is an authenticated web portal (login required for chat, complaints, admin). It does not need complex server-side rendering (SSR) for public SEO.
  * **Lightning-fast developer experience:** Vite uses native ES modules (ESM) in development, making server start and Hot Module Replacement (HMR) virtually instant.
  * **Decoupled deployment:** The frontend builds to pure static HTML/CSS/JS and deploys free on Vercel's global CDN, while the backend runs independently on Render.
* **Why not Next.js?**
  * Next.js introduces a Node.js server runtime, complex routing rules, and server actions. When your backend is already in Python/FastAPI, adding a secondary Node.js backend layer adds needless complexity.

---

## 9. Telegram Bot Integration: Webhooks vs Long Polling

### Q11: Why Webhook mode for the Telegram Bots instead of Long Polling?
* **Why Webhooks:**
  * **Event-driven:** Telegram pushes updates to the FastAPI `/api/telegram/student` endpoint only when a message arrives.
  * **Zero idle resource consumption:** The server doesn't keep a thread or loop constantly asking Telegram "Do you have new messages?".
  * **Single unified server:** Both the web API and Telegram bot endpoints run within the same FastAPI process on one port.
* **Why not Long Polling?**
  * Long polling requires a continuous background polling loop, which wastes network bandwidth, server threads, and can cause issues during container redeployments.

---

## 10. Document Processing: pdfplumber + PyPDF2

### Q12: Why pdfplumber instead of plain text extractors or OCR?
* Official NIT Silchar notices often contain tables (dates, fee structures, schedules) and structured columns.
* Plain extractors (like basic `pypdf`) scramble table columns together into unreadable text.
* `pdfplumber` extracts text while respecting visual coordinates and table layouts.
* OCR (Tesseract) was avoided for standard digital PDFs because it is computationally heavy and slow; standard PDF text parsing is 100x faster and requires no external binary dependencies.

---

## 11. Quick Summary Cheat Sheet

| Component | Choice | Top Alternative | Main Reason for Choice |
| :--- | :--- | :--- | :--- |
| **Backend** | **FastAPI** | Flask / Django | Async speed for AI I/O, Pydantic validation, lightweight |
| **LLM Inference** | **Groq (Llama 3.3 70B)** | OpenAI GPT-4o | 300+ tok/s streaming speed, free/low cost, top accuracy |
| **Vector Search** | **Supabase (pgvector)** | Pinecone / Chroma | Single DB for SQL + vectors, no sync issues, hybrid search |
| **Database** | **PostgreSQL** | MongoDB | Relational integrity for complaints/votes, RLS security |
| **Chat Streaming** | **Server-Sent Events (SSE)** | WebSockets | Unidirectional server stream, native HTTP, simpler |
| **Frontend** | **React + Vite** | Next.js | Pure static SPA, fast Vite HMR, decoupled from Python API |
| **Bot Delivery** | **Telegram Webhook** | Long Polling | Event-driven, low resource usage, runs inside FastAPI |
| **Ingestion** | **pdfplumber** | Basic PyPDF / OCR | Accurate table & layout parsing without heavy OCR dependencies |
