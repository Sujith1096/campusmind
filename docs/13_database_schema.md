# Database Schema — Supabase Tables and Relationships

## Overview

CampusMind uses Supabase (PostgreSQL) with the `pgvector` extension for vector similarity search.

All tables are in the `public` schema. The backend uses the `service_role` key, which bypasses Row-Level Security (RLS).

---

## Table: `profiles`

Stores student user profiles. Auto-created by a Supabase trigger on `auth.users` insert.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid (PK) | Same UUID as `auth.users.id` |
| `email` | text | Student email (nits.ac.in) |
| `name` | text | Full name |
| `username` | text (UNIQUE) | Username (alphanumeric + underscore) |
| `scholar_id` | text (UNIQUE) | 7-digit registration number |
| `telegram_chat_id` | text | Linked Telegram chat ID (nullable) |
| `memories` | JSONB | Persistent profile facts (department, hostel, etc.) |
| `created_at` | timestamp | Account creation time |

**Indexes:**
- Unique on `username`
- Unique on `scholar_id`
- Index on `telegram_chat_id`

**Referenced by:** `chats`, `complaints`, `user_notifications`, `knowledge_gaps`

---

## Table: `chats`

One row per chat session.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid (PK) | Auto-generated UUID |
| `user_id` | uuid (FK → profiles.id) | Owner |
| `title` | text | Auto-generated from first message (max 50 chars) |
| `created_at` | timestamp | Creation time |

**Relationships:**
- `user_id` → `profiles.id` (CASCADE DELETE)
- One chat → many messages

---

## Table: `messages`

One row per chat message (user or bot).

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid (PK) | Auto-generated UUID |
| `chat_id` | uuid (FK → chats.id) | Parent chat session |
| `role` | text | `"user"` or `"bot"` |
| `content` | text | Message text |
| `created_at` | timestamp | Message time |

**Relationships:**
- `chat_id` → `chats.id` (CASCADE DELETE)

---

## Table: `documents`

Stores RAG document chunks with pgvector embeddings.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid (PK) | Auto-generated UUID |
| `content` | text | Chunk text (max ~800 chars) |
| `metadata` | JSONB | Source info, content_type, notice_id, regn_no, etc. |
| `embedding` | vector(1536) | Gemini Embedding-2 vector |
| `created_at` | timestamp | Insertion time |

**Indexes:**
- `ivfflat` or `hnsw` index on `embedding` (cosine distance)
- GIN index on `metadata` JSONB

**Metadata shape (PDF chunks):**
```json
{
    "source": "exam_schedule.pdf",
    "filename": "exam_schedule.pdf",
    "page": 1,
    "content_type": "table",
    "department": "Administration",
    "regn_no": "2101001"  (if hostel allotment row)
}
```

**Metadata shape (notice chunks):**
```json
{
    "source": "notice_uuid",
    "filename": "Fee Notice (Notice).txt",
    "notice_id": "uuid",
    "notice_type": "fee_notice",
    "title": "Fee Payment Reminder",
    "category": "fee_notice",
    "content_type": "text",
    "audience": "All Students"
}
```

**PostgreSQL Function:** `hybrid_search_documents(query_text, query_embedding, match_count, filter_metadata)`

Combines:
- Vector cosine similarity (`embedding <=> query_embedding`)
- Full-text search (`to_tsvector(content) @@ websearch_to_tsquery(query_text)`)

Returns ranked results with `similarity` score.

---

## Table: `notices`

Tracks broadcast notices (both PDF and text).

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid (PK) | Auto-generated UUID |
| `title` | text | Notice title |
| `content` | text | Notice content / summary |
| `notice_type` | text | `holiday`, `exam_notice`, `fee_notice`, `student_notice`, `scholarship`, `internship`, `event_notice`, `general` |
| `source_type` | text | `"pdf"` or `"text"` |
| `source_file` | text | PDF filename if source_type is pdf (nullable) |
| `scholar_ids` | JSONB | Array of targeted scholar IDs (empty = broadcast) |
| `is_broadcast` | boolean | True if sent to all students |
| `notified_count` | int | Number of students notified |
| `created_at` | timestamp | Broadcast time |

---

## Table: `user_notifications`

One row per student notification (fan-out from notices).

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid (PK) | Auto-generated UUID |
| `notice_id` | uuid (FK → notices.id) | Parent notice |
| `user_id` | uuid (FK → profiles.id) | Recipient |
| `scholar_id` | text | Scholar ID (denormalized for quick lookup) |
| `notification_title` | text | Displayed title |
| `notification_message` | text | Displayed message |
| `is_read` | boolean | Read status (default false) |
| `created_at` | timestamp | Notification time |

**Indexes:**
- Index on `user_id`
- Index on `notice_id`

---

## Table: `complaints`

One row per student complaint.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid (PK) | Auto-generated UUID |
| `user_id` | uuid (FK → profiles.id) | Reporter |
| `scholar_id` | text | Reporter's scholar ID |
| `student_name` | text | Reporter's name |
| `title` | text | LLM-generated complaint title (max 60 chars) |
| `description` | text | Full complaint text |
| `category` | text | `hostel`, `academic`, `admin`, `facility`, `mess`, `transport`, `general` |
| `status` | text | `open`, `in_progress`, `resolved`, `dismissed` |
| `staff_role` | text | `electrical`, `cleaning`, `maintenance`, `mess_manager`, `watchmen`, `null` |
| `scope` | text | `MESS`, `ROOM_SHARED`, `ROOM_INDIVIDUAL`, `COMMON_AREA` |
| `hostel_id` | uuid (FK → hostels.id) | Linked hostel (nullable) |
| `room_number` | text | Room number (nullable) |
| `mess_id` | uuid (FK → hostels.id) | Linked mess hostel (nullable) |
| `hostel_details` | JSONB | Enriched hostel allotment data |
| `vote_count` | int | Number of upvotes |
| `created_at` | timestamp | Filing time |

---

## Table: `complaint_votes`

Tracks which users voted on which complaints (prevents double-voting).

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid (PK) | Auto-generated UUID |
| `complaint_id` | uuid (FK → complaints.id) | Target complaint |
| `user_id` | uuid (FK → profiles.id) | Voter |
| `scholar_id` | text | Voter's scholar ID |
| `created_at` | timestamp | Vote time |

**Unique constraint:** `(complaint_id, user_id)` — prevents duplicate votes.

---

## Table: `hostels`

Reference data for all campus hostels.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid (PK) | Auto-generated UUID |
| `name` | text | Official hostel name (e.g., "BH-4") |
| `code` | text | Short code (e.g., "bh4") |
| `aliases` | JSONB | Array of alternate names/nicknames |
| `gender` | text | `"male"`, `"female"`, or `"mixed"` |
| `target_years` | text | Batch years (e.g., "1st & 2nd Year") |
| `sharing_description` | text | Room sharing details |
| `mess_id` | uuid (FK → self) | Linked mess hostel ID |
| `mess_name` | text | Assigned mess name |
| `telegram_group_id` | text | Staff Telegram group ID for this hostel |

---

## Table: `bot_sessions`

Stores stateful session data for both Telegram bots and web chat complaint dialogue.

| Column | Type | Description |
|--------|------|-------------|
| `chat_id` | text (PK) | Telegram chat_id or web chat UUID |
| `state` | text | Current session state string |
| `data` | JSONB | Session data payload |
| `updated_at` | timestamp | Last update |

**States used:**
- `awaiting_scholar_id` (Telegram student bot)
- `awaiting_complaint` (Telegram student bot)
- `complaint_awaiting_hostel` (Web chat complaint dialogue)
- `complaint_awaiting_room` (Web chat complaint dialogue)
- `complaint_auto_submitting` (Web chat auto-submit flow)

---

## Table: `knowledge_gaps`

Logs student queries that couldn't be answered by the RAG system.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid (PK) | Auto-generated UUID |
| `query` | text | The unanswered student question |
| `user_id` | uuid | Student who asked (nullable) |
| `confidence` | float | RAG retrieval max_score at time of failure |
| `category` | text | General category (default "general") |
| `status` | text | `"pending"` or `"resolved"` |
| `created_at` | timestamp | Log time |

---

## Entity Relationships

```
auth.users (Supabase)
    │
    └─► profiles (1:1)
            │
            ├─► chats (1:N)
            │       └─► messages (1:N)
            │
            ├─► complaints (1:N)
            │       └─► complaint_votes (1:N)
            │
            └─► user_notifications (1:N)
                    └─► notices (N:1)

hostels ────────────────► complaints.hostel_id
hostels (mess) ──────────► complaints.mess_id
hostels.mess_id ─────────► hostels.id (self-ref)

documents (no FK — standalone pgvector store)
bot_sessions (no FK — keyed by string chat_id)
knowledge_gaps (soft FK on user_id)
```

---

## Supabase Storage

**Bucket:** `campus-documents`
- **Access:** Public (CDN-served)
- **File size limit:** 50MB
- **Contents:** PDF documents uploaded by admin

Used as the permanent source of truth for PDFs (Render has ephemeral disk — files written to local disk are lost on redeploy).

PDF serving logic (`GET /api/documents/{filename}/view`):
1. Try Supabase Storage first (cloud, always available)
2. Fallback to local `data/pdfs/` cache (dev environment)
