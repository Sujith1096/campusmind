# API Reference — Complete Endpoint Documentation

## Base URL

- **Development:** `http://localhost:8000`
- **Production:** Configured via `FRONTEND_URL` / Render deployment URL

---

## Authentication

### Student Routes
All student routes require:
```
Authorization: Bearer {supabase_jwt_access_token}
```

### Admin Routes
All `/api/admin/*` routes require:
```
Authorization: Bearer {ADMIN_SECRET}
```

---

## Auth Endpoints

### POST /api/auth/signup

Register a new student account.

**Request:**
```json
{
    "email": "student@nits.ac.in",
    "password": "password123",
    "name": "Ravi Kumar",
    "username": "ravi_k",
    "scholar_id": "2101001"
}
```

**Response 200:**
```json
{ "message": "Sign up successful! Please check your email for confirmation." }
```

**Errors:**
- 422: Validation failures (domain, scholar_id format, duplicate)
- 400: Supabase auth error

---

### POST /api/auth/login

Authenticate with email or username.

**Request:**
```json
{
    "identifier": "ravi_k",
    "password": "password123"
}
```

**Response 200:**
```json
{
    "session": {
        "access_token": "eyJ...",
        "refresh_token": "abc...",
        "expires_at": 1234567890
    },
    "user": {
        "id": "uuid",
        "email": "student@nits.ac.in",
        "name": "Ravi Kumar",
        "username": "ravi_k",
        "scholar_id": "2101001"
    }
}
```

---

### POST /api/auth/forgot-password

Trigger a password reset email.

**Request:**
```json
{ "identifier": "student@nits.ac.in" }
```

**Response 200:**
```json
{ "message": "Password reset email sent. Please check your inbox." }
```

---

### POST /api/auth/reset-password

Complete the password reset.

**Request:**
```json
{
    "access_token": "token-from-email",
    "new_password": "newpass123"
}
```

**Response 200:**
```json
{ "message": "Password has been reset successfully." }
```

---

### POST /api/auth/admin/login

Admin authentication.

**Request:**
```json
{
    "username": "admin",
    "password": "admin_secret"
}
```

**Response 200:**
```json
{ "token": "admin_secret_value" }
```

---

## Chat Endpoints

### POST /api/chat/stream _(Primary)_

**Auth:** Student JWT

Stream RAG answer as Server-Sent Events.

**Request:**
```json
{
    "query": "What is the hostel fee?",
    "chat_id": "uuid-or-null",
    "metadata_filter": null
}
```

**Response:** `text/event-stream`
```
data: {"token": "The "}
data: {"token": "hostel "}
data: {"token": "fee is..."}
data: {"done": true, "sources": [{"source": "fees.pdf", ...}], "chat_id": "uuid", "title": "..."}
```

If complaint detected:
```
data: {"token": "I understand — that sounds like a Hostel issue. Which hostel are you in?"}
data: {"done": true, "sources": [], "chat_id": "uuid", "title": "..."}
```

---

### POST /api/chat _(Fallback)_

**Auth:** Student JWT

Non-streaming chat (full JSON response).

**Request:** Same as `/api/chat/stream`

**Response 200:**
```json
{
    "answer": "The hostel fee for...",
    "context": ["chunk1...", "chunk2..."],
    "metadata": [{"source": "fees.pdf"}],
    "chat_id": "uuid",
    "title": "What is the hostel fee?"
}
```

---

### GET /api/chats

**Auth:** Student JWT

List all chat sessions for the user.

**Response 200:**
```json
[
    {"id": "uuid", "title": "Hostel fee query", "created_at": "..."},
    {"id": "uuid2", "title": "Exam schedule", "created_at": "..."}
]
```

---

### DELETE /api/chats/{chat_id}

**Auth:** Student JWT

Delete a chat session (ownership verified).

**Response 200:**
```json
{ "message": "Chat deleted successfully." }
```

**403:** Chat not found or not owned by user.

---

### GET /api/chats/{chat_id}/messages

**Auth:** Student JWT

Fetch all messages in a chat session.

**Response 200:**
```json
[
    {"role": "user", "content": "What is the hostel fee?", "created_at": "..."},
    {"role": "bot", "content": "The hostel fee is...", "created_at": "..."}
]
```

---

## Complaint Endpoints

### GET /api/complaints

**Auth:** Student JWT

Get the authenticated student's own complaints.

**Response 200:**
```json
[
    {
        "id": "uuid",
        "title": "Fan not working",
        "category": "hostel",
        "status": "open",
        "scope": "ROOM_SHARED",
        "vote_count": 3,
        "created_at": "..."
    }
]
```

---

### POST /api/complaints

**Auth:** Student JWT

Submit a complaint directly (non-chat submission).

**Request:**
```json
{
    "description": "My room fan is not working",
    "hostel_id": "hostel-uuid",
    "room_number": "204"
}
```

**Response 200:**
```json
{
    "complaint": {"id": "uuid", ...},
    "similar": [...],
    "category": "hostel",
    "title": "Room fan not working",
    "scope": "ROOM_SHARED"
}
```

---

### GET /api/complaints/open

**Auth:** Student JWT

Get all open complaints (for voting dashboard).

---

### POST /api/complaints/{complaint_id}/vote

**Auth:** Student JWT

Upvote a complaint.

**Response 200:**
```json
{ "message": "Vote recorded successfully.", "vote_count": 5 }
```

**409:** Already voted.

---

### GET /api/admin/complaints

**Auth:** Admin

Get all complaints. Supports query params: `?status=open&category=hostel`

---

### PATCH /api/admin/complaints/{complaint_id}/status

**Auth:** Admin

Update complaint status.

**Request:**
```json
{ "status": "in_progress" }
```

**Valid statuses:** `open`, `in_progress`, `resolved`, `dismissed`

---

## Notice / Document Endpoints

### POST /api/admin/upload

**Auth:** Admin

Upload a PDF for ingestion.

**Request:** `multipart/form-data` with `file` field (PDF only)

**Response 200:**
```json
{
    "message": "Successfully ingested 'exam_schedule.pdf'!",
    "content_type_detected": "table",
    "chunks_created": 24,
    "agent": {
        "notified": 180,
        "doc_type": "exam_notice",
        "skipped": false,
        "is_broadcast": true
    }
}
```

---

### GET /api/admin/documents

**Auth:** Admin

List all ingested document sources.

**Response 200:**
```json
[
    {
        "filename": "exam_schedule.pdf",
        "chunk_count": 24,
        "content_type": "table",
        "created_at": "..."
    }
]
```

---

### DELETE /api/admin/documents/{filename}

**Auth:** Admin

Cascade-delete a document (chunks + notices + user notifications + storage).

**Response 200:**
```json
{ "message": "Deleted document 'exam_schedule.pdf' and all associated notifications successfully." }
```

---

### GET /api/documents/{filename}/view

**Auth:** None (public)

Serve a PDF for inline viewing. Tries Supabase Storage first, then local cache.

**Response:** `application/pdf` (inline)

---

### POST /api/admin/notices

**Auth:** Admin

Broadcast a text notice.

**Request:**
```json
{
    "title": "Fee Payment Reminder",
    "content": "All students must pay their semester fees by 15th October..."
}
```

**Response 200:**
```json
{
    "message": "Notice posted and notifications dispatched.",
    "notice_id": "uuid",
    "notice_type": "fee_notice",
    "icon": "💰",
    "is_broadcast": true,
    "students_notified": 450,
    "scholar_ids_found": [],
    "scholar_ids_not_found": [],
    "rag_chunks_indexed": 2
}
```

---

### GET /api/admin/notices-list

**Auth:** Admin

List all posted text/PDF notices.

---

### DELETE /api/admin/notices/{notice_id}

**Auth:** Admin

Delete a notice and its user notifications.

---

## Notification Endpoints

### GET /api/notifications

**Auth:** Student JWT

Get student's notifications (newest first, max 50).

**Response 200:**
```json
[
    {
        "id": "uuid",
        "notice_id": "notice-uuid",
        "notification_title": "Fee Payment Reminder",
        "notification_message": "Please pay your fee by Oct 15.",
        "is_read": false,
        "notice_type": "fee_notice",
        "icon": "💰",
        "source_type": "text",
        "source_file": null,
        "notice_content": "All students must pay...",
        "created_at": "..."
    }
]
```

---

### PATCH /api/notifications/read-all

**Auth:** Student JWT

Mark all notifications as read.

**Response 200:**
```json
{ "message": "All notifications marked as read." }
```

---

### PATCH /api/notifications/{notif_id}/read

**Auth:** Student JWT

Mark single notification as read (ownership verified).

**Response 200:**
```json
{ "message": "Notification marked as read." }
```

---

## Knowledge Gap Endpoints

### GET /api/admin/knowledge-gaps

**Auth:** Admin

**Query params:** `?status=pending`

Returns list of unanswered student questions.

---

### POST /api/admin/knowledge-gaps/{gap_id}/approve

**Auth:** Admin

Approve and answer a knowledge gap (auto-ingests into RAG).

**Request:**
```json
{
    "answer": "The Guest House can be booked by contacting the Dean's office...",
    "question": "How to book the campus guest house?"
}
```

---

### DELETE /api/admin/knowledge-gaps/{gap_id}

**Auth:** Admin

Dismiss a knowledge gap.

---

## Webhook Endpoints

### POST /webhook/telegram

Telegram bot webhook. Receives bot updates (no auth — Telegram validates via token in URL).

### POST /webhook/staff

Staff bot webhook.

---

## Error Response Format

All errors return:
```json
{
    "error": "Human-readable message",
    "status_code": 422
}
```

| HTTP Status | Exception Class | Meaning |
|------------|----------------|---------|
| 401 | UnauthorizedException | Missing/invalid token |
| 403 | ForbiddenException | Access denied (IDOR protection) |
| 404 | NotFoundException | Resource not found |
| 409 | ConflictException | Duplicate (already voted, etc.) |
| 422 | ValidationException | Invalid request data |
| 500 | InternalServerErrorException | Server error |
