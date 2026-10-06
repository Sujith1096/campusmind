# Notice Pipeline — PDF Ingestion, Text Notices, Notification Dispatch

## Overview

The notice pipeline handles two admin workflows:
- **Workflow A**: Upload a PDF → parse → embed → classify → notify relevant students → index into RAG
- **Workflow B**: Post a text notice → classify → notify → index into RAG

Both workflows automatically dispatch in-app notifications and optionally send Telegram pushes.

---

## Files Involved

| File | Role |
|------|------|
| `backend/app/services/notice_service.py` | Orchestrator for both workflows + student CRUD |
| `backend/app/services/notice_agent.py` | 3-stage agent: classify, extract, craft, dispatch |
| `backend/app/services/pdf_processor.py` | PDF parsing into content chunks |
| `backend/app/routers/notices.py` | REST endpoints |
| `backend/app/repositories/notice_repository.py` | notices + user_notifications DB ops |
| `backend/app/repositories/document_repository.py` | documents (pgvector) DB ops |
| `frontend/src/components/admin/DocumentIngestion.jsx` | PDF upload UI |
| `frontend/src/components/admin/NoticeBroadcast.jsx` | Text notice UI |
| `frontend/src/components/admin/KnowledgeInsights.jsx` | Knowledge gaps UI |
| `frontend/src/components/chat/NotificationDrawer.jsx` | Student notification drawer |
| `frontend/src/hooks/useNotifications.js` | Frontend notifications state |

---

## Workflow A: PDF Upload + Ingestion

### Endpoint: `POST /api/admin/upload`
**Auth:** `Depends(require_admin)` — admin JWT Bearer

### `upload_pdf(filename, file_obj) -> Dict`

**File:** `backend/app/services/notice_service.py`

```
1. Validate: must end with .pdf

2. Upload to Supabase Storage (campus-documents bucket):
   supabase.storage.from_(BUCKET_NAME).upload(path=filename, file=file_bytes)
   → fallback: verify download exists if upload raises

3. Save temporary file to data/pdfs/{filename}

4. Parse PDF → chunks:
   chunks = process_pdf(file_path, source_name=filename)
   Each chunk: {"content": str, "metadata": {"source": ..., "content_type": ...}}

5. Clear old chunks: doc_repo.delete_document_by_filename(filename)

6. Embed + store in batches of 10:
   for batch in chunks[0:10, 10:20, ...]:
       embeddings = await _embed_with_retry(texts)  → Gemini embeddings
       doc_repo.insert_documents_batch(rows)
       await asyncio.sleep(2)  → rate-limit backoff

7. Rollback on error:
   - delete partial chunks
   - remove from Supabase Storage
   - delete local file

8. Agentic layer (non-fatal if it fails):
   a. classify_document(first_excerpt, filename) → doc_type, summary
   b. if doc_type in NOTIFY_TYPES:
       extract_scholar_ids(all_texts) → regex finds 7-digit IDs
       if found_ids: resolve_scholar_ids(found_ids) → targeted users
       else: get_all_students() → broadcast to all
       notice_repo.create_notice(...)
       dispatch_notifications(notice_id, users, title, msg, doc_type)

Returns:
{
    "message": "Successfully ingested 'filename'!",
    "content_type_detected": "table/text/mixed",
    "chunks_created": 42,
    "agent": {
        "notified": 120,
        "doc_type": "fee_notice",
        "skipped": false
    }
}
```

---

## PDF Processor

**File:** `backend/app/services/pdf_processor.py`

### `process_pdf(file_path, source_name) -> List[Dict]`

Parses a PDF using pdfplumber (tables) + PyPDF2 (text). Produces chunks with metadata.

**Strategies:**
1. Extract tables → format as pipe-separated rows
2. Extract text per page → split by paragraph breaks + size limits
3. Detect content_type: `table`, `text`, or `mixed`

Each chunk:
```json
{
    "content": "Registration No: 2101001 | Name: ...",
    "metadata": {
        "source": "Hostel Allotment.pdf",
        "filename": "Hostel Allotment.pdf",
        "page": 1,
        "content_type": "table",
        "department": "Administration"
    }
}
```

Special handling for hostel allotment PDFs: each row (one student's allotment) becomes its own chunk with `regn_no` in metadata for direct personal record lookup.

---

## Notice Agent — 3-Stage Pipeline

**File:** `backend/app/services/notice_agent.py`

### Stage 1: `classify_document(first_chunk_text, filename) -> dict`

Sends first 300 chars + filename to Groq LLM. Returns:
```json
{
    "doc_type": "fee_notice",
    "is_targeted": true,
    "summary": "Fee payment reminder for B.Tech students"
}
```

Document types:
| Type | Examples |
|------|---------|
| `holiday` | Holiday calendar, public holiday notice |
| `exam_notice` | Exam schedule, supplementary exams, results |
| `fee_notice` | Fee payment reminder, fine notice |
| `student_notice` | Circular for specific students |
| `scholarship` | Merit list, scholarship disbursement |
| `internship` | Internship/placement offer |
| `event_notice` | Fest, workshop, seminar |
| `general` | Syllabus, timetable, handbook (no notification) |

Types in `NOTIFY_TYPES` trigger student notifications. `general` does not.

### Stage 2: `extract_scholar_ids(chunk_texts) -> list[str]`

Pure regex extraction — zero LLM cost:
```python
re.compile(r'\b\d{7}\b')
```
Finds all 7-digit numbers across all chunk texts. Used to target specific students.

If no IDs found → broadcast to all students.

### Stage 3: `craft_notification(doc_type, summary, is_broadcast, title) -> dict`

Calls Groq LLM to write a friendly student notification. Returns:
```json
{
    "title": "Fee Payment Reminder",
    "message_template": "Your semester fee payment deadline is approaching. Please pay at the bank counter."
}
```

Strips leftover template placeholders `{date}`, `{time}`, etc.

### `dispatch_notifications(notice_id, users, title, message_template, doc_type) -> int`

Batch inserts `user_notifications` rows (50 per batch).
Also sends Telegram push to users with linked `telegram_chat_id`.

Returns count of notifications sent.

### `chunk_notice_text(title, content, notice_id, notice_type, is_broadcast) -> list`

Splits text notice into 800-char chunks for RAG indexing. Each chunk tagged with `notice_id`, `notice_type`, `audience` metadata.

---

## Workflow B: Text Notice Broadcast

### Endpoint: `POST /api/admin/notices`

### `post_text_notice(title, content) -> Dict`

```
1. classify_document(content[:300], title) → doc_type, summary
2. extract_scholar_ids([content]) → specific IDs or empty (broadcast)
3. resolve_scholar_ids(found_ids) or get_all_students()
4. notice_repo.create_notice({title, content, notice_type, source_type="text", ...})
5. dispatch_notifications(notice_id, users, title, msg, doc_type)
6. chunk_notice_text(title, content, notice_id, doc_type)
7. embed chunks → doc_repo.insert_documents_batch()
```

Returns:
```json
{
    "message": "Notice posted and notifications dispatched.",
    "notice_id": "uuid",
    "notice_type": "exam_notice",
    "icon": "📝",
    "is_broadcast": false,
    "students_notified": 45,
    "scholar_ids_found": ["2101001", "2101002"],
    "scholar_ids_not_found": [],
    "rag_chunks_indexed": 3
}
```

---

## Document Management

### `list_documents() -> List[Dict]`
Calls `doc_repo.list_all_document_sources()` → groups by filename, returns chunk counts and metadata.

### `delete_document(filename) -> Dict`

Cascade delete:
1. Delete all RAG chunks from `documents` table by filename
2. Find all parent notices matching filename/title
3. Delete all `user_notifications` for those notices
4. Delete RAG chunks tied by `notice_id`/`source_id`
5. Delete notice rows
6. Remove from Supabase Storage CDN
7. Remove from local disk cache

---

## Student Notification CRUD

### `get_user_notifications(user_id) -> List[Dict]`

Fetches `user_notifications` (last 50), then enriches each with parent notice metadata:
- `notice_type` + icon
- `source_type` (pdf/text)
- `source_file` (PDF filename for view link)
- `notice_title`, `notice_content`
- `is_broadcast`

### `mark_one_read(notif_id, user_id) -> None`
Marks single notification read. Raises `PermissionError` if not found/owned.

### `mark_all_read(user_id) -> None`
Marks all notifications for user as read.

---

## Knowledge Gaps Feature

**File:** `backend/app/routers/notices.py`

### `GET /api/admin/knowledge-gaps`
Lists unanswered student queries logged by `memory_service.record_unanswered_query()`.

### `POST /api/admin/knowledge-gaps/{gap_id}/approve`
Admin provides an answer. The system:
1. Constructs `"FAQ: {question}"` title + content
2. Calls `post_text_notice()` → ingests into RAG as FAQ chunk
3. Marks gap as resolved

### `DELETE /api/admin/knowledge-gaps/{gap_id}`
Dismisses the gap without ingesting.

---

## Notice Repository

**File:** `backend/app/repositories/notice_repository.py`

| Function | Description |
|----------|-------------|
| `create_notice(data)` | INSERT into notices |
| `get_all_notices(limit)` | Fetch all notices newest first |
| `delete_notice_by_id(notice_id)` | Cascade delete notice + user_notifications |
| `create_user_notifications_batch(rows, batch_size)` | Batch insert user_notifications |
| `get_user_notifications(user_id, limit)` | Fetch student's notifications |
| `get_notice_types_by_ids(notice_ids)` | Batch fetch notice metadata map |
| `mark_notification_read(notif_id, user_id)` | Mark single as read (ownership check) |
| `mark_all_notifications_read(user_id)` | Mark all as read |

---

## Document Repository

**File:** `backend/app/repositories/document_repository.py`

| Function | Description |
|----------|-------------|
| `execute_hybrid_search(query_text, query_embedding, match_count, filter_metadata)` | Supabase RPC: hybrid_search_documents |
| `insert_documents_batch(rows)` | Batch INSERT into documents (pgvector) |
| `delete_document_by_filename(filename)` | DELETE chunks by metadata->source |
| `list_all_document_sources()` | GROUP BY filename with chunk counts |
| `find_hostel_allotment_chunk(scholar_id)` | Find chunk where metadata->regn_no matches |

---

## Frontend Components

### `DocumentIngestion.jsx` (Admin)
- Drag-and-drop PDF upload
- Shows ingestion result: chunks created, notifications sent, doc_type detected
- Lists all ingested documents with delete option
- PDF view button

### `NoticeBroadcast.jsx` (Admin)
- Title + content text form
- Shows broadcast result: students notified, scholar IDs found
- Lists recent notices with delete option

### `KnowledgeInsights.jsx` (Admin)
- Lists pending knowledge gaps (unanswered student questions)
- Approve button → opens answer form
- Dismiss button → removes gap

### `NotificationDrawer.jsx` (Student)
- Bell icon in sidebar header
- Slide-in drawer with notification list
- Mark as read / mark all read
- PDF view link for PDF-sourced notices
- Type icons (emoji) per notice_type

### `useNotifications.js` Hook
| Function | API Call |
|----------|---------|
| `loadNotifications()` | GET `/api/notifications` |
| `markRead(id)` | PATCH `/api/notifications/{id}/read` |
| `markAllRead()` | PATCH `/api/notifications/read-all` |
| `unreadCount` | Computed from notifications list |
