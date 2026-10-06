# Repository Layer — Database Access Functions

## Overview

The repository layer is the only place where Supabase database operations happen. Services call repository functions; they never touch `supabase.table()` directly.

Each repository maps to one or more Supabase tables.

---

## chat_repository.py

**File:** `backend/app/repositories/chat_repository.py`
**Tables:** `chats`, `messages`

| Function | Parameters | Description |
|----------|-----------|-------------|
| `create_chat(user_id, title)` | user_id: str, title: str | INSERT into chats, return created row |
| `get_chat_by_id_and_user(chat_id, user_id)` | both str | SELECT WHERE id=chat_id AND user_id=user_id (IDOR protection) |
| `get_user_chats(user_id)` | user_id: str | SELECT all chats for user, ORDER BY created_at DESC |
| `delete_chat(chat_id, user_id)` | both str | DELETE chat WHERE owned by user, returns bool |
| `add_message(chat_id, role, content)` | role: "user" or "bot" | INSERT into messages |
| `get_chat_messages(chat_id)` | chat_id: str | SELECT all messages ORDER BY created_at ASC |
| `get_recent_history(chat_id, limit)` | limit: int | SELECT last N messages, returns reversed (chronological) |

---

## complaint_repository.py

**File:** `backend/app/repositories/complaint_repository.py`
**Tables:** `complaints`, `complaint_votes`, `hostels`

| Function | Parameters | Description |
|----------|-----------|-------------|
| `create_complaint(data)` | data: dict | INSERT complaint row, return created row |
| `get_user_complaints(user_id)` | user_id: str | SELECT user's complaints, newest first |
| `get_user_active_open_tickets(user_id)` | user_id: str | SELECT open/in_progress complaints for dedup |
| `get_open_complaints_by_scope(scope, mess_id, hostel_id, room_number, limit)` | various | Scope-filtered open complaints for similar search |
| `has_user_voted(complaint_id, user_id)` | both str | Check if vote row exists → bool |
| `record_vote(complaint_id, user_id, scholar_id)` | all str | INSERT into complaint_votes |
| `increment_vote_count(complaint_id)` | complaint_id: str | Atomic increment votes, return new count |
| `get_all_complaints(filters)` | filters: dict | Admin: all complaints with optional filter |
| `update_complaint_status(complaint_id, status)` | status: str | UPDATE status field |
| `get_all_hostels()` | — | SELECT all rows from hostels table |
| `get_hostel_by_id(hostel_id)` | hostel_id: str | SELECT single hostel row |

---

## document_repository.py

**File:** `backend/app/repositories/document_repository.py`
**Tables:** `documents` (pgvector)

| Function | Parameters | Description |
|----------|-----------|-------------|
| `execute_hybrid_search(query_text, query_embedding, match_count, filter_metadata)` | all typed | Supabase RPC: `hybrid_search_documents(...)` → returns chunks with similarity scores |
| `insert_documents_batch(rows)` | rows: List[Dict] | Batch INSERT {content, metadata, embedding} into documents |
| `delete_document_by_filename(filename)` | filename: str | DELETE WHERE metadata->>'source' = filename |
| `list_all_document_sources()` | — | GROUP BY filename, return unique sources with chunk counts |
| `find_hostel_allotment_chunk(scholar_id)` | scholar_id: str | SELECT WHERE metadata->>'regn_no' = scholar_id LIMIT 1 |

### Hybrid Search RPC

The PostgreSQL function `hybrid_search_documents` combines:
- **Vector similarity** (pgvector cosine distance on 1536-dim embeddings)
- **Full-Text Search** (PostgreSQL `to_tsvector` + `websearch_to_tsquery`)

Signature (called via Supabase RPC):
```python
supabase.rpc("hybrid_search_documents", {
    "query_text": query_text,
    "query_embedding": query_embedding,
    "match_count": match_count,
    "filter_metadata": filter_metadata  # Optional JSONB filter
})
```

Returns rows: `{id, content, metadata, similarity}`

---

## knowledge_gap_repository.py

**File:** `backend/app/repositories/knowledge_gap_repository.py`
**Tables:** `knowledge_gaps`

| Function | Parameters | Description |
|----------|-----------|-------------|
| `log_knowledge_gap(query, user_id, confidence, category)` | all typed | INSERT gap row |
| `get_all_gaps(status)` | status: str ("pending"/"resolved") | SELECT gaps by status, newest first |
| `get_gap_by_id(gap_id)` | gap_id: str | SELECT single gap |
| `resolve_gap(gap_id, status)` | both str | UPDATE status (e.g., "resolved") |
| `delete_gap(gap_id)` | gap_id: str | DELETE gap row |

---

## notice_repository.py

**File:** `backend/app/repositories/notice_repository.py`
**Tables:** `notices`, `user_notifications`

| Function | Parameters | Description |
|----------|-----------|-------------|
| `create_notice(data)` | data: dict | INSERT notice row, return created |
| `get_all_notices(limit)` | limit: int | SELECT all notices, newest first |
| `delete_notice_by_id(notice_id)` | notice_id: str | DELETE notice + cascade user_notifications |
| `create_user_notifications_batch(rows, batch_size)` | rows: List[Dict], batch_size: int | Batch INSERT into user_notifications |
| `get_user_notifications(user_id, limit)` | both typed | SELECT user's notifications, newest first |
| `get_notice_types_by_ids(notice_ids)` | notice_ids: List[str] | Batch SELECT notices → dict keyed by id |
| `mark_notification_read(notif_id, user_id)` | both str | UPDATE is_read=True WHERE owned by user |
| `mark_all_notifications_read(user_id)` | user_id: str | UPDATE all user's notifications |

---

## user_repository.py

**File:** `backend/app/repositories/user_repository.py`
**Tables:** `profiles`

| Function | Parameters | Description |
|----------|-----------|-------------|
| `get_profile_by_id(user_id)` | user_id: str | SELECT profile by UUID |
| `get_email_by_username(username)` | username: str | SELECT email WHERE username matches |
| `check_username_exists(username)` | username: str | Returns bool |
| `check_scholar_id_exists(scholar_id)` | scholar_id: str | Returns bool |
| `check_email_exists(email)` | email: str | Returns bool |
| `get_profile_by_scholar_id(scholar_id)` | scholar_id: str | Find profile by scholar_id |
| `get_profile_by_telegram_chat_id(chat_id)` | chat_id: str | Find profile by telegram_chat_id |
| `link_telegram_chat_id(user_id, chat_id)` | both str | UPDATE profiles SET telegram_chat_id |
| `get_all_student_profiles()` | — | SELECT all profiles (for broadcast) |
| `get_profiles_by_scholar_ids(ids)` | ids: List[str] | SELECT profiles WHERE scholar_id IN (...) |
| `get_telegram_enabled_profiles(user_ids)` | user_ids: List[str] | SELECT profiles WHERE telegram_chat_id IS NOT NULL AND id IN (...) |
| `update_user_memories(user_id, facts)` | facts: dict | UPDATE profiles SET memories = memories || facts::jsonb |
| `get_user_memories(user_id)` | user_id: str | SELECT memories JSONB column |

---

## Design Principles

### No Direct DB Access in Services
Services import repositories:
```python
import app.repositories.complaint_repository as complaint_repo
```
All DB calls go through the repository layer. This makes services easier to test and maintains separation of concerns.

### Row-Level Security Bypass
The Supabase client uses the `service_role` key which bypasses RLS. All authorization is enforced at the API layer via `get_current_user()` and `require_admin()` dependencies.

### IDOR Protection
Every operation that accesses user-specific data (chat, complaints, notifications) includes a `user_id` filter:
```python
.eq("user_id", user_id)
```
This prevents one user from accessing another user's data even if they know the ID.
