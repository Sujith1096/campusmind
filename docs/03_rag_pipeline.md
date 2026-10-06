# RAG Pipeline — Hybrid Retrieval + LLM Answer Generation

## Overview

The RAG (Retrieval-Augmented Generation) pipeline is the core AI engine of CampusMind. It combines:
1. **Semantic search** via Gemini embeddings + pgvector cosine similarity
2. **Full-Text Search (FTS)** via PostgreSQL's `to_tsvector` / `websearch_to_tsquery`
3. **Ground-truth context injection** (hostel directory, recent notices)
4. **Personal academic record lookup** (by scholar_id)
5. **Conversation memory** (student profile facts + rolling chat summary)
6. **Scoped LLM generation** via Groq (campus-only responses)

---

## Files Involved

| File | Role |
|------|------|
| `backend/app/services/rag_service.py` | Core RAG engine (retrieval + generation) |
| `backend/app/core/key_pool.py` | Multi-key failover for Gemini + Groq |
| `backend/app/repositories/document_repository.py` | pgvector hybrid_search RPC |
| `backend/app/repositories/complaint_repository.py` | `get_all_hostels()` for hostel context |
| `backend/app/repositories/notice_repository.py` | `get_all_notices()` for notice context |
| `backend/app/services/memory_service.py` | Student memory + chat compression |

---

## Data Flow

```
User Query
    │
    ├─► [1] get_gemini_embedding_async(query)
    │       └─ GeminiKeyPool → POST /v1beta/models/gemini-embedding-2:embedContent
    │           → 1536-dim float vector
    │
    ├─► [2] retrieve_context(query, metadata_filter)
    │       └─ hybrid_search(query_text, query_embedding, match_count=8)
    │           └─ doc_repo.execute_hybrid_search()
    │               └─ Supabase RPC: hybrid_search_documents(...)
    │                   → up to 8 candidate chunks
    │       └─ Filter: similarity >= 0.018
    │       └─ Deduplicate: Jaccard overlap > 0.85 on first 200 chars
    │       → top 4 unique chunks
    │
    ├─► [3] fetch_personal_record(scholar_id)  [if personal result query]
    │       └─ supabase.table("documents").eq("metadata->regn_no", scholar_id)
    │
    ├─► [4] fetch_campus_hostels_context()
    │       └─ complaint_repo.get_all_hostels()
    │       → formatted hostel directory string
    │
    ├─► [5] fetch_recent_notices_context()
    │       └─ notice_repo.get_all_notices(limit=6)
    │       → formatted last 6 notices string
    │
    ├─► [6] memory_service.get_student_memory_context(user_id)
    │       → persistent student profile facts block
    │
    ├─► [7] memory_service.get_compressed_chat_history(chat_id, chat_history)
    │       → (summary_context, recent_4_messages)
    │
    ├─► [8] _build_system_instruction(...)
    │       → Assembles full system prompt with all context blocks
    │
    └─► [9] groq_pool.chat_completion / async_chat_completion_stream
            → LLM answer (streamed tokens or full JSON)
```

---

## Functions in rag_service.py

### `get_gemini_embedding(text: str) -> List[float]`
**Sync** wrapper. Delegates to `gemini_pool.get_embedding(text)`.
Returns 1536-dimensional embedding vector.

### `get_gemini_embedding_async(text: str) -> List[float]`
**Async** wrapper. Delegates to `gemini_pool.get_embedding_async(text)`.
Used in the main RAG flow to avoid blocking the event loop.

### `hybrid_search(query_text, query_embedding, match_count, filter_metadata) -> List[Dict]`
Calls `doc_repo.execute_hybrid_search()` which issues a Supabase RPC call to the PostgreSQL function `hybrid_search_documents`. Returns list of document chunks with `content`, `metadata`, and `similarity` fields.

### `retrieve_context(query, metadata_filter) -> List[Dict]`
Full retrieval pipeline:
1. Embeds query via `get_gemini_embedding_async`
2. Runs `hybrid_search` (8 candidates)
3. Filters: `similarity >= 0.018` (MIN_SCORE)
4. Deduplicates: Jaccard character-set overlap > 0.85 on first 200 chars
5. Returns top 4 unique chunks

### `fetch_personal_record(scholar_id: str) -> Optional[Dict]`
Directly queries `documents` table for a row where `metadata->regn_no` matches the scholar's registration number. Used for "my result" type queries.

### `is_personal_result_query(query: str) -> bool`
Keyword matcher against list:
```
"my result", "my marks", "my sgpa", "my cgpa", "my grade", "my score",
"my semester", "my performance", "my subject", "how did i", "did i pass",
"my gpa", "my points", "my transcript", "my academic"
```

### `fetch_campus_hostels_context() -> str`
Fetches all hostels from DB via `complaint_repo.get_all_hostels()` and formats them as a ground-truth directory block injected into the system prompt. Includes name, gender, target_years, sharing_description, mess_name.

### `fetch_recent_notices_context() -> str`
Fetches last 6 notices via `notice_repo.get_all_notices(limit=6)` and formats them as an official announcements block. Includes title, content (first 350 chars), notice_type, date.

### `_build_system_instruction(...) -> str`
Assembles the complete system prompt from blocks:
- `personal_context` — student's own academic record (if applicable)
- `student_memory` — persistent profile facts
- `hostels_context` — official hostel directory
- `notices_context` — recent notice broadcasts
- `summary_context` — compressed older conversation turns
- `context_text` — RAG retrieved document chunks
- `user_context` — active student name/scholar_id/email

Contains:
- **Scope restriction** — hard refusal for non-campus questions with exact message
- **Anti-hallucination rules** — 5 strict grounding rules
- **Response rules** — formatting, complaint intake invitation, etc.

### `_is_unanswered_fallback(text: str) -> bool`
Detects if the LLM response is a "don't have that information" fallback. Handles Unicode apostrophes. Triggers `memory_service.record_unanswered_query()` for knowledge gap tracking.

### `get_answer(query, metadata_filter, user_info, chat_history, chat_id) -> Dict`
**Non-streaming** RAG pipeline. Returns:
```json
{
    "answer": "...",
    "context": ["chunk1", "chunk2"],
    "metadata": [{"source": "...", ...}]
}
```
Used by `/api/chat` fallback endpoint and Telegram bot.

### `get_answer_stream(query, metadata_filter, user_info, chat_history, chat_id)`
**Async generator** streaming version. Yields SSE lines:
```
data: {"token": "word"}
data: {"token": " by"}
...
data: {"done": true, "sources": [...]}
```
Used by `/api/chat/stream` (primary endpoint). Internally uses `groq_pool.async_chat_completion_stream()`.

---

## System Prompt Structure

```
[STUDENT'S OWN ACADEMIC RECORD] (if personal query + scholar_id match)
[PERSISTENT STUDENT PROFILE MEMORY]
[OFFICIAL CAMPUS HOSTELS AND MESS DIRECTORY]
[LATEST OFFICIAL CAMPUS NOTICES]
[PREVIOUS CONVERSATION CONTEXT] (compressed summary)

Institutional document excerpts:
[Source: filename.pdf]
<chunk content>
---
[Source: filename2.pdf]
<chunk content>

Active Logged-In Student: name, scholar_id, email

CRITICAL SCOPE RESTRICTION — campus-only
CRITICAL ANTI-HALLUCINATION RULES
General response rules
```

---

## Knowledge Gap Tracking

When `max_score < 0.025` (low confidence) OR the answer is a fallback:
- `memory_service.record_unanswered_query(query, user_id, confidence)` is called
- This logs to the `knowledge_gaps` table
- Admin can review and approve these to inject FAQ answers into RAG

---

## Score Thresholds

| Threshold | Purpose |
|-----------|---------|
| `>= 0.018` | Minimum score to include a chunk in retrieval candidates |
| `>= 0.025` | Minimum score to include source metadata in response + avoid knowledge gap log |
| `> 0.85` | Jaccard set overlap to consider two chunks as duplicate |
