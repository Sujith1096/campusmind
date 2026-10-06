# Chat Pipeline — Session Management, SSE Streaming, Complaint Routing

## Overview

The chat pipeline handles all student-bot interactions. It supports:
- Multi-turn conversation with persistent chat sessions
- Real-time SSE (Server-Sent Events) token streaming
- Automatic complaint detection and routing BEFORE RAG runs
- Background student fact extraction from conversation content

---

## Files Involved

| File | Role |
|------|------|
| `backend/app/routers/chat.py` | HTTP endpoints for chat + session management |
| `backend/app/services/chat_service.py` | Non-streaming chat orchestrator |
| `backend/app/services/rag_service.py` | RAG retrieval + LLM generation |
| `backend/app/services/complaint_agent.py` | `classify_complaint()` |
| `backend/app/services/complaint_dialogue_agent.py` | Multi-turn complaint session |
| `backend/app/services/memory_service.py` | Fact extraction + chat compression |
| `backend/app/repositories/chat_repository.py` | chats + messages DB operations |
| `frontend/src/hooks/useChat.js` | Frontend chat state management |
| `frontend/src/api/chat.js` | Frontend chat API calls |
| `frontend/src/pages/ChatPage.jsx` | Chat page container |
| `frontend/src/components/chat/MessageList.jsx` | Message rendering |
| `frontend/src/components/chat/Sidebar.jsx` | Chat session list |

---

## Backend: Streaming Chat Flow (Primary)

### Endpoint: `POST /api/chat/stream`

**File:** `backend/app/routers/chat.py`

**Auth:** `Depends(get_current_user)` — requires JWT Bearer token

**Request body:**
```json
{
    "query": "What is the fee for 3rd semester?",
    "chat_id": "uuid-or-null",
    "metadata_filter": null
}
```

**Step-by-step:**

```
1. get_current_user(token)          → validates JWT → user_id
2. fetch_profile(user_id)           → user_info dict (name, scholar_id, etc.)
3. Resolve chat session:
   - If chat_id is null:
       chat_repo.create_chat(user_id, title)  → new chat_id
   - If chat_id provided:
       chat_repo.get_chat_by_id_and_user(chat_id, user_id)
       → raises ForbiddenException if not found (IDOR protection)
4. chat_repo.add_message(chat_id, "user", query)  → persist user message
5. Return StreamingResponse(_stream_response(...), media_type="text/event-stream")
```

### `_stream_response(user_id, user_info, query, chat_id, title, metadata_filter)`

Internal async generator:

```
Step A: Background fact extraction
    asyncio.create_task(to_thread(memory_service.extract_and_save_user_facts))
    → runs in thread pool, 0ms streaming impact

Step B: Check active complaint session
    has_active_complaint_session(chat_id)
    → if True:
        handle_complaint_turn(chat_id, query, user_info)
        → yields {"token": dialogue_reply}
        → yields {"done": true, "sources": [], "chat_id": ..., "title": ...}
        → returns (skips RAG)

Step C: New complaint detection
    classify_complaint(query, active_tickets)
    → if is_complaint AND confidence >= 0.60 AND category != "not_complaint":
        start_complaint_session(chat_id, query, classification, user_info)
        → yields {"token": intake_prompt}
        → yields {"done": true, ...}
        → returns (skips RAG)

Step D: RAG streaming
    get_recent_history(chat_id, limit=12)
    async for sse_line in get_answer_stream(query, ...):
        → yields each token SSE line
        → on "done" event: attaches chat_id and title
    chat_repo.add_message(chat_id, "bot", full_answer)  → persist bot reply
```

### SSE Message Format

```
data: {"token": "The "}
data: {"token": "hostel "}
data: {"token": "fee "}
...
data: {"done": true, "sources": [{"source": "fees.pdf", ...}], "chat_id": "uuid", "title": "..."}
```

---

## Backend: Non-Streaming Chat (Fallback)

### Endpoint: `POST /api/chat`

**File:** `backend/app/routers/chat.py`

Calls `chat_service.handle_chat(...)` and returns full JSON response.

### `handle_chat(user_id, user_info, query, chat_id, metadata_filter) -> Dict`

**File:** `backend/app/services/chat_service.py`

5-step pipeline:

```
Step 1: Resolve / create chat session
    chat_repo.create_chat(user_id, title)           [new]
    chat_repo.get_chat_by_id_and_user(chat_id)      [existing]
    → raises PermissionError if IDOR

Step 2: Persist user message
    chat_repo.add_message(chat_id, "user", query)

Step 3: Fetch history
    chat_repo.get_recent_history(chat_id, limit=6)

Step 3b: Complaint session shortcut
    has_active_complaint_session(chat_id)
    → if True: handle_complaint_turn() → persist + return

Step 3c: New complaint detection
    classify_complaint(query, active_tickets)
    → if complaint: start_complaint_session() → persist + return

Step 4: RAG pipeline
    get_answer(query, metadata_filter, user_info, chat_history)

Step 5: Persist bot reply
    chat_repo.add_message(chat_id, "bot", result["answer"])
```

Returns:
```json
{
    "answer": "...",
    "sources": [...],
    "chat_id": "uuid",
    "title": "..."
}
```

---

## Session Management Endpoints

### `GET /api/chats`
Returns all chat sessions for the authenticated user (newest first).
Calls `chat_service.get_user_chats(user_id)` → `chat_repo.get_user_chats(user_id)`.

### `DELETE /api/chats/{chat_id}`
Deletes a chat session if it belongs to the user.
Calls `chat_service.delete_chat(chat_id, user_id)` → raises `ForbiddenException` if not found.

### `GET /api/chats/{chat_id}/messages`
Returns all messages for a chat session.
Calls `chat_service.get_chat_messages(chat_id, user_id)` → raises `PermissionError` if not owned.

---

## Chat Repository Functions

**File:** `backend/app/repositories/chat_repository.py`

| Function | SQL Operation | Description |
|----------|--------------|-------------|
| `create_chat(user_id, title)` | INSERT into chats | Creates new chat session |
| `get_chat_by_id_and_user(chat_id, user_id)` | SELECT + WHERE | IDOR-safe chat lookup |
| `get_user_chats(user_id)` | SELECT ORDER BY created_at DESC | List user's chats |
| `delete_chat(chat_id, user_id)` | DELETE WHERE | Remove chat + messages |
| `add_message(chat_id, role, content)` | INSERT into messages | Save user or bot message |
| `get_chat_messages(chat_id)` | SELECT ORDER BY created_at | Full message history |
| `get_recent_history(chat_id, limit)` | SELECT LIMIT N ORDER DESC | Recent N messages for RAG context |

---

## Frontend Chat Flow

### Hook: `useChat.js`

**File:** `frontend/src/hooks/useChat.js`

State managed:
- `messages` — current conversation messages
- `chats` — sidebar list of all chat sessions
- `currentChatId` — active session UUID
- `isLoading` — streaming in progress flag

Key functions:

#### `sendMessage(query)`
1. Adds user message to local state immediately (optimistic)
2. Calls `chatApi.streamMessage(query, currentChatId)` → `POST /api/chat/stream`
3. Reads SSE stream with `response.body.getReader()`
4. Parses each `data: {...}` chunk, appends tokens to bot message in real-time
5. On `done` event: updates `currentChatId`, refreshes chat list

#### `loadChat(chatId)`
Calls `chatApi.getMessages(chatId)` → `GET /api/chats/{chatId}/messages`

#### `deleteChat(chatId)`
Calls `chatApi.deleteChat(chatId)` → `DELETE /api/chats/{chatId}`

#### `startNewChat()`
Resets `messages` and `currentChatId` to null

### API Functions

**File:** `frontend/src/api/chat.js`

| Function | Endpoint | Method |
|----------|---------|--------|
| `streamMessage(query, chatId)` | `/api/chat/stream` | POST → SSE |
| `sendMessage(query, chatId)` | `/api/chat` | POST |
| `getChats()` | `/api/chats` | GET |
| `getMessages(chatId)` | `/api/chats/{chatId}/messages` | GET |
| `deleteChat(chatId)` | `/api/chats/{chatId}` | DELETE |

---

## Complaint Confidence Threshold

Both `chat.py` (stream endpoint) and `chat_service.py` (non-stream) use:
```python
_COMPLAINT_CONFIDENCE_THRESHOLD = 0.60
```

If `classify_complaint()` returns `is_complaint=True` AND `confidence >= 0.60` AND `category != "not_complaint"`, the complaint intake dialogue takes over instead of RAG.

---

## Key Design: Why Complaint Detection Fires Before RAG

Without this ordering, a complaint like "My room fan is broken" would:
1. Trigger RAG → returns generic "contact hostel office" text
2. Then try to start complaint intake

This creates a confusing mixed response. By detecting complaints FIRST:
1. RAG is skipped entirely
2. The bot immediately starts the structured complaint intake dialogue
3. Clean, focused user experience with no contradictory messages
