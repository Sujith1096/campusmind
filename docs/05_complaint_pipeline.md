# Complaint Pipeline — Detection, Dialogue, Ingestion, Staff Dispatch

## Overview

The complaint system is a 4-stage agentic pipeline that:
1. **Classifies** messages to detect complaints (LLM-based)
2. **Enriches** with hostel/room data from DB or dialogue
3. **Checks** for duplicates and similar open tickets
4. **Ingests** the complaint and dispatches to relevant ground staff via Telegram

The dialogue agent handles multi-turn conversational intake directly inside the chat interface.

---

## Files Involved

| File | Role |
|------|------|
| `backend/app/services/complaint_agent.py` | 4-stage funnel: classify, enrich, dedup, ingest |
| `backend/app/services/complaint_dialogue_agent.py` | Multi-turn chat intake (hostel/room collection) |
| `backend/app/services/complaint_service.py` | CRUD service for admin |
| `backend/app/routers/complaints.py` | REST endpoints |
| `backend/app/repositories/complaint_repository.py` | DB operations (complaints, votes, hostels) |
| `backend/app/services/staff_bot.py` | Staff Telegram bot for complaint dispatch |
| `frontend/src/hooks/useComplaints.js` | Student complaint state |
| `frontend/src/hooks/useAdminComplaints.js` | Admin complaint management |
| `frontend/src/components/chat/MyComplaintsModal.jsx` | Student complaint tracker |
| `frontend/src/components/admin/ComplaintManagement.jsx` | Admin dashboard |

---

## Stage 1: Classification — `classify_complaint()`

**File:** `backend/app/services/complaint_agent.py`
**Function:** `classify_complaint(text, active_tickets) -> dict`

Sends a 400-char excerpt to Groq LLM with a structured prompt. Returns:

```json
{
    "is_complaint": true,
    "category": "hostel",
    "title": "Room fan not working",
    "confidence": 0.95,
    "needs_room": true,
    "staff_role": "electrical",
    "scope": "ROOM_SHARED",
    "duplicate_of_id": null
}
```

### Categories
| Category | Examples |
|----------|---------|
| `hostel` | Room fixtures, doors, windows |
| `academic` | Internal marks, exam issues |
| `admin` | Fee, scholarship, certificate |
| `facility` | Campus infrastructure |
| `mess` | Food quality, hygiene |
| `transport` | Bus, vehicles |
| `general` | Other grievances |

### Staff Roles
| Role | Handles |
|------|---------|
| `electrical` | Lights, fans, power, switches, wiring |
| `cleaning` | Garbage, bathrooms, pest control |
| `maintenance` | Furniture, plumbing, doors, windows |
| `mess_manager` | Food quality, dining, mess water |
| `watchmen` | Security, entry/exit, theft |
| `none` | Academic/admin issues (no hostel staff) |

### Scope Values
| Scope | Description |
|-------|------------|
| `MESS` | Food/dining hall issues |
| `ROOM_SHARED` | Shared fixtures in a room (fan, light, door) |
| `ROOM_INDIVIDUAL` | Personal items (bed, table, wardrobe) |
| `COMMON_AREA` | Corridors, bathrooms, geysers, campus |

### Semantic Duplicate Detection
If `active_tickets` list is provided, LLM checks if the new complaint is semantically identical to an existing open ticket (even with different wording). Sets `duplicate_of_id` to the matching ticket ID.

---

## Stage 2: Hostel Enrichment — `enrich_hostel_details()`

**Function:** `enrich_hostel_details(scholar_id) -> dict`

Calls `doc_repo.find_hostel_allotment_chunk(scholar_id)` to find the student's hostel allotment document chunk. Parses pipe-separated key:value pairs from the chunk text.

Returns keys like: `hostel_name`, `room_no`, `allocated_hostel`, `hostel_no`, etc.

---

## Stage 3: Similar Complaint Search — `find_similar_complaints()`

**Function:** `find_similar_complaints(complaint_text, title, scope, mess_id, hostel_id, room_number) -> List[dict]`

- Skips for `scope == "ROOM_INDIVIDUAL"` (personal items are unique per student)
- Fetches open complaints in the same scope boundary (same hostel/mess/room)
- Computes **Jaccard word overlap** between input and each candidate
- Returns top 5 matches with `similarity >= 0.20` OR `word_overlap >= 3`

---

## Stage 4: Ingestion — `process_complaint()`

**Function:** `process_complaint(text, user_info, hostel_id, room_number) -> dict`

Full pipeline:
```
1. get_user_active_open_tickets(user_id)   → fetch open tickets for semantic dedup
2. classify_complaint(text, active_tickets) → LLM classification
3. Check duplicate_of_id → if duplicate found: return {"error": "already_open"}
4. resolve mess_id from hostel
5. find_similar_complaints() → scope-aware similar tickets
6. enrich_hostel_details(scholar_id) → auto-enrichment if hostel category
7. complaint_repo.create_complaint(insert_data) → INSERT into complaints table
8. complaint_repo.record_vote(complaint_id, user_id) → auto-vote by reporter
9. send_complaint_to_staff(...) → Telegram dispatch
```

Returns:
```json
{
    "complaint": { "id": "uuid", ... },
    "similar": [...],
    "hostel_details": {...},
    "category": "hostel",
    "title": "Fan not working",
    "scope": "ROOM_SHARED"
}
```

---

## Multi-Turn Dialogue Agent

**File:** `backend/app/services/complaint_dialogue_agent.py`

The dialogue agent manages a stateful multi-turn conversation to collect hostel and room info from the student inside the chat interface.

### Session States

| State | Description |
|-------|------------|
| `complaint_awaiting_hostel` | Bot asked "Which hostel?" — waiting for student reply |
| `complaint_awaiting_room` | Bot asked "What is your room number?" |
| `complaint_auto_submitting` | Auto-enrichment found hostel + room, submitting |

Sessions stored in `bot_sessions` table keyed by `chat_id`.

### Session Helpers

| Function | Description |
|----------|-------------|
| `_get_session(chat_id)` | Fetch session state + data from `bot_sessions` |
| `_set_session(chat_id, state, data)` | Upsert session state + data |
| `_clear_session(chat_id)` | Delete session for this chat_id |

### Public API

#### `has_active_complaint_session(chat_id) -> bool`
Returns True if an in-progress complaint session exists for this chat_id. Called by `chat_service.py` and `chat.py` before each message.

#### `start_complaint_session(chat_id, complaint_text, classification, user_info) -> str`

Called when complaint is detected. Flow:
```
1. Check if LLM already flagged duplicate → return "already have active ticket" message
2. Try auto-enrichment from hostel allotment docs:
   a. find_hostel_allotment_chunk(scholar_id)
   b. Parse hostel + room from chunk
   c. Fuzzy-match hostel name against DB
   d. If hostel found AND room found → auto-submit immediately
   e. If hostel found BUT room needed → ask only for room
3. If auto-enrichment fails → ask for hostel manually
```

Returns the first bot prompt string (hostel question or duplicate notice).

#### `handle_complaint_turn(chat_id, user_message, user_info) -> Optional[str]`

Processes one user turn in the dialogue:
```
STATE_AWAITING_HOSTEL:
    _fuzzy_match_hostel(user_message, hostels)
    → if not found: return error with available hostels list
    → if needs_room: transition to STATE_AWAITING_ROOM
    → else: _submit_and_respond()

STATE_AWAITING_ROOM:
    Check for cancellation keywords
    Check for hostel correction signals ("i meant", "actually", etc.)
    → re-run hostel matching if correction
    Validate room number format (≤15 chars, contains alphanumeric)
    → _submit_and_respond()
```

Returns `None` if session not found (cleared — fall through to RAG).

#### `_fuzzy_match_hostel(user_input, hostels) -> Optional[Dict]`

4-priority matching:
1. Exact match vs name, code, or alias
2. Substring match vs code or alias (word boundary)
3. Number match (e.g., "4" matches hostel with "4" in name)
4. Best token overlap excluding noise words

#### `_submit_and_respond(chat_id, data, user_info) -> str`

Calls `process_complaint()` with collected data. Returns formatted confirmation:
```
Complaint Filed Successfully!

Title: Fan not working
Category: Hostel
Location: BH-4, Room 204
Complaint ID: `abc12345`

Dispatched to hostel electrician. Track via My Complaints in sidebar.
[N similar open issues linked — your report adds priority!]
```

### Cancel Keywords

`cancel`, `nevermind`, `never mind`, `stop`, `quit`, `abort`, `no complaint`, `forget it`, `skip`, `nope`, `exit`, `leave it`

---

## Vote on Complaint — `vote_on_complaint()`

**Function:** `vote_on_complaint(complaint_id, user_info) -> dict`

```
1. complaint_repo.has_user_voted(complaint_id, user_id) → guard against double-vote
2. complaint_repo.record_vote(complaint_id, user_id, scholar_id)
3. complaint_repo.increment_vote_count(complaint_id)
```

Returns updated vote count.

---

## REST API Endpoints

**File:** `backend/app/routers/complaints.py`

| Method | Endpoint | Auth | Description |
|--------|---------|------|-------------|
| GET | `/api/complaints` | Student JWT | Get student's own complaints |
| POST | `/api/complaints` | Student JWT | Submit new complaint |
| GET | `/api/complaints/open` | Student JWT | Get all open complaints (for voting) |
| POST | `/api/complaints/{id}/vote` | Student JWT | Upvote a complaint |
| GET | `/api/admin/complaints` | Admin | Get all complaints with filters |
| PATCH | `/api/admin/complaints/{id}/status` | Admin | Update complaint status |

---

## Complaint Repository

**File:** `backend/app/repositories/complaint_repository.py`

| Function | Description |
|----------|-------------|
| `create_complaint(data)` | INSERT into complaints |
| `get_user_complaints(user_id)` | Fetch student's own complaints |
| `get_user_active_open_tickets(user_id)` | Fetch open/in_progress tickets for dedup |
| `get_open_complaints_by_scope(scope, mess_id, hostel_id, room_number)` | Scope-filtered open complaints |
| `has_user_voted(complaint_id, user_id)` | Check if user already voted |
| `record_vote(complaint_id, user_id, scholar_id)` | Insert vote row |
| `increment_vote_count(complaint_id)` | Atomic increment of vote_count |
| `get_all_complaints(filters)` | Admin: fetch all with optional status/category filter |
| `update_complaint_status(complaint_id, status)` | Admin: update status |
| `get_all_hostels()` | Fetch all hostel rows (name, gender, mess_id, aliases, etc.) |
| `get_hostel_by_id(hostel_id)` | Single hostel lookup |

---

## Staff Bot Dispatch

**File:** `backend/app/services/staff_bot.py`

### `send_complaint_to_staff(complaint_id, title, description, category, staff_role, hostel_id, hostel_name, room_number, student_name, scope, mess_id)`

Finds the staff Telegram group/channel for the given `staff_role` and `hostel_id` (or `mess_id` for mess issues). Sends a formatted message:

```
NEW COMPLAINT: Fan not working
Category: Hostel | Scope: ROOM_SHARED
Location: BH-4, Room 204
Student: Ravi Kumar
ID: abc12345

Description: The ceiling fan in my room has stopped working...
```

---

## Frontend Components

### `MyComplaintsModal.jsx`
- Lists student's own complaints with status icons
- Shows vote count and complaint ID
- Links to `useComplaints.js` hook

### `ComplaintBanner.jsx`
- Appears in chat after complaint is filed
- Shows "View My Complaints" button

### `ComplaintManagement.jsx` (Admin)
- Table of all complaints
- Status update dropdown
- Filter by category / status
- Vote count display
- Links to `useAdminComplaints.js` hook

### `useComplaints.js` Hook
| Function | API Call |
|----------|---------|
| `loadComplaints()` | GET `/api/complaints` |
| `submitComplaint(data)` | POST `/api/complaints` |
| `voteOnComplaint(id)` | POST `/api/complaints/{id}/vote` |

### `useAdminComplaints.js` Hook
| Function | API Call |
|----------|---------|
| `loadAllComplaints(filters)` | GET `/api/admin/complaints` |
| `updateStatus(id, status)` | PATCH `/api/admin/complaints/{id}/status` |
