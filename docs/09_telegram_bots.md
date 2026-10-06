# Telegram Bots — Student Bot and Staff Bot

## Overview

CampusMind has two Telegram bots:
1. **Student Bot** — Allows students to query the knowledge base, file complaints, view notifications, and track complaint status via Telegram
2. **Staff Bot** — Receives complaint dispatches forwarded by the system to relevant ground staff

Both are webhook-based (Telegram pushes updates to the API server) and maintain persistent session state in the `bot_sessions` Supabase table.

---

## Files Involved

| File | Role |
|------|------|
| `backend/app/services/telegram_bot.py` | Student Telegram bot |
| `backend/app/services/staff_bot.py` | Staff Telegram bot + complaint dispatch |
| `backend/app/routers/webhooks.py` | Webhook endpoints |

---

## Student Bot

**File:** `backend/app/services/telegram_bot.py`

### Configuration
```python
BOT_TOKEN = settings.TELEGRAM_BOT_TOKEN
TELEGRAM_API = f"https://api.telegram.org/bot{BOT_TOKEN}"
```

### Session State Management

Uses `bot_sessions` table + in-memory fallback dict.

| Function | Description |
|----------|-------------|
| `_get_bot_state(chat_id)` | Fetch state from DB first, fallback to `_bot_state_fallback` dict |
| `_set_bot_state(chat_id, state, data)` | Upsert state to DB + update fallback dict |

**States:**
- `awaiting_scholar_id` — New user, waiting for 7-digit scholar ID to link account
- `awaiting_complaint` — User typed `/complaint`, waiting for complaint description
- `None` — No active session, normal mode

---

### Bot Commands

| Command | Handler | Description |
|---------|---------|-------------|
| `/start` | `handle_update()` | Sets state to `awaiting_scholar_id`, prompts for scholar ID |
| `/help` | `handle_update()` | Shows command list |
| `/complaint` | `handle_update()` | Sets state to `awaiting_complaint` |
| `/mycomplaints` | `_handle_my_complaints()` | Shows 5 recent complaints with status |
| `/notifications` | `_handle_notifications()` | Shows 5 recent notifications |

---

### `handle_update(update, _db) `

Main update handler called by the webhook endpoint:

```
1. Extract chat_id + text from update.message
2. Lookup user_info by chat_id: user_repo.get_profile_by_telegram_chat_id(chat_id)
3. Check current state: _get_bot_state(chat_id)

   STATE = "awaiting_scholar_id":
       _link_scholar_id(chat_id, text)

   STATE = "awaiting_complaint":
       _handle_complaint_submission(chat_id, text, user_info)

4. Handle /start → set state, prompt for scholar ID
5. Handle /help → send command list
6. Guard: if not user_info → prompt to link account first
7. Handle /complaint → set state to "awaiting_complaint"
8. Handle /mycomplaints → _handle_my_complaints(chat_id, user_id)
9. Handle /notifications → _handle_notifications(chat_id, user_id)
10. Default (free text) → _handle_rag_query(chat_id, text, user_info)
```

---

### `_link_scholar_id(chat_id, scholar_id_text)`

Validates 7-digit format, looks up student in DB, links `telegram_chat_id` to their profile:
```python
user_repo.link_telegram_chat_id(user_id, chat_id)
```

Sends welcome message with available commands.

---

### `_handle_rag_query(chat_id, query, user_info)`

```python
result = get_answer(query, user_info=user_info)
answer = result.get("answer")
send_message(chat_id, answer)
```

Uses the non-streaming RAG pipeline. Converts `**bold**` to `*bold*` for Telegram Markdown.

---

### `_handle_complaint_submission(chat_id, text, user_info)`

```python
classification = classify_complaint(text)
if not classification.get("is_complaint"):
    → send "doesn't look like a complaint" message
    return
result = process_complaint(text, user_info)
→ send formatted confirmation or error
```

---

### `_handle_my_complaints(chat_id, user_id)`

Queries `complaints` table for user's 5 most recent complaints. Formats with status emoji (🔴 Open, 🟡 In Progress, 🟢 Resolved, ⚫ Dismissed).

---

### `_handle_notifications(chat_id, user_id)`

Queries `user_notifications` for 5 most recent. Shows read/unread status with 🔴 indicator.

---

### `send_message(chat_id, text, parse_mode, reply_markup)`

Posts to Telegram via httpx:
```
POST https://api.telegram.org/bot{TOKEN}/sendMessage
{chat_id, text, parse_mode: "Markdown"}
```

### `send_telegram_push(chat_id, title, message, icon)`

Used by `notice_agent.dispatch_notifications()` to push a notice to a student's Telegram:
```
{icon} *{title}*

{message}
```

---

### `setup_webhook() -> None`

Called on FastAPI startup via lifespan:
```python
POST https://api.telegram.org/bot{TOKEN}/setWebhook
{"url": settings.TELEGRAM_WEBHOOK_URL}
```

Registers the bot to push updates to `/webhook/telegram` endpoint.

---

## Staff Bot

**File:** `backend/app/services/staff_bot.py`

### `send_complaint_to_staff(complaint_id, title, description, category, staff_role, hostel_id, hostel_name, room_number, student_name, scope, mess_id)`

Main dispatch function called from `complaint_agent.process_complaint()`.

```
1. Determine target channel based on staff_role + hostel_id
   → staff_bot_channels table lookup or fallback to default group
   
2. Format complaint message:
   NEW COMPLAINT: {title}
   Category: {category} | Scope: {scope}
   Location: {hostel_name}, Room {room_number}
   Student: {student_name}
   ID: {short_id}
   
   Description: {description}

3. Send via Telegram Bot API to appropriate channel
```

**Staff channel routing:**
- `electrical` → hostel electrician group
- `cleaning` → housekeeping group
- `maintenance` → maintenance group
- `mess_manager` → mess management group
- `watchmen` → security group

Channel IDs are configured per hostel in the database or environment.

### `setup_staff_webhook() -> None`

Called on startup to register the staff bot's webhook URL:
```python
settings.STAFF_BOT_WEBHOOK_URL  →  /webhook/staff
```

---

## Webhook Endpoints

**File:** `backend/app/routers/webhooks.py`

### `POST /webhook/telegram`

Receives Telegram update, calls `handle_update(update)`.

```python
@router.post("/webhook/telegram")
async def telegram_webhook(update: dict):
    handle_update(update)
    return {"ok": True}
```

### `POST /webhook/staff`

Receives staff bot updates (e.g., staff acknowledging complaint via `/ack`):

```python
@router.post("/webhook/staff")
async def staff_webhook(update: dict):
    handle_staff_update(update)
    return {"ok": True}
```

---

## Telegram Flow: Student Account Linking

```
Student opens Telegram → /start
    ↓
Bot: "Welcome! Please enter your 7-digit Scholar ID:"
    ↓
Student: "2101001"
    ↓
_link_scholar_id():
    user_repo.get_profile_by_scholar_id("2101001")
    user_repo.link_telegram_chat_id(user_id, telegram_chat_id)
    ↓
Bot: "Account linked! Welcome, Ravi Kumar 👋"
    ↓
Student can now:
    - Ask any campus question (free text → RAG)
    - /complaint → file via bot
    - /notifications → view notices
    - /mycomplaints → track status
```

---

## Telegram Flow: Complaint via Telegram

```
Student: /complaint
    ↓
Bot: "Please describe your issue in a few sentences:"
    ↓
Student: "My room fan is not working"
    ↓
_handle_complaint_submission():
    classify_complaint(text)     → is_complaint=True, category=hostel
    process_complaint(text, user_info)
    → saves to DB, dispatches to staff bot
    ↓
Bot: "Complaint Filed! Category: Hostel. Ground staff notified."
```

---

## Telegram Flow: Notice Push

When admin uploads a PDF or broadcasts a notice:
```
dispatch_notifications() in notice_agent.py:
    user_repo.get_telegram_enabled_profiles(user_ids)
    for p in tg_profiles:
        send_telegram_push(p["telegram_chat_id"], title, msg, icon)
    ↓
Students receive: "📝 *Exam Schedule Released*\n\nMid-semester exams scheduled..."
```

---

## Bot Session Table Schema

Table: `bot_sessions`

| Column | Type | Description |
|--------|------|-------------|
| `chat_id` | text (PK) | Telegram chat_id (string) |
| `state` | text | Current state string |
| `data` | JSONB | Arbitrary session data |
| `updated_at` | timestamp | Last update time |

Note: The same `bot_sessions` table is also used by `complaint_dialogue_agent.py` for web chat complaint sessions (keyed by chat session UUID instead of Telegram chat_id).
