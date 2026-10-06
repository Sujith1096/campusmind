# Memory Service — Student Profile Memory and Chat Compression

## Overview

The memory service provides two capabilities:
1. **Persistent Student Profile Memory** — extracts and saves student facts (program, hostel, career focus, etc.) from conversation messages and injects them into future RAG prompts
2. **Conversation Compression** — compresses older turns into a rolling summary to keep LLM token usage bounded

Also handles **knowledge gap tracking** — logging unanswered queries so admins can review and inject answers into the knowledge base.

---

## File

`backend/app/services/memory_service.py`

---

## Part 1: Student Fact Extraction

### `extract_and_save_user_facts(user_id, query)`

Runs in a **background thread** via `asyncio.to_thread()` — zero streaming latency impact.

Applies 11 regex patterns to the query to extract student facts:

| Pattern | Captures | Trigger Context |
|---------|---------|----------------|
| `_PROGRAM_PATTERN` | B.Tech, M.Tech, MCA, Ph.D, etc. | "i am", "student", "pursuing", "doing" |
| `_DEPT_PATTERN` | CSE, ECE, Mechanical, Civil, EEE, etc. | "i am in", "my branch", "dept" |
| `_YEAR_PATTERN` | 1st year, 2nd year, 3rd sem, etc. | "i am in", "my year", "sem" |
| `_SECTION_PATTERN` | Section A, Sec B, Group G1, Batch B2 | (always, if match found) |
| `_RESIDENT_PATTERN` | Day Scholar, Hosteler | (always, if match found) |
| `_HOSTEL_PATTERN` | BH-4, GH-1, Aryabhatta, Ramanujan | "i live in", "my hostel" |
| `_ROOM_PATTERN` | Room no. 204, A-12 | (always, if match found) |
| dietary | Vegetarian / Non-Vegetarian | "mess", "diet", "food" + "veg" |
| `_CAREER_PATTERN` | SDE, AI/ML, GATE, UPSC, etc. | "target", "interested in", "career" |
| `_ROLE_PATTERN` | CR, Mess Secretary, Club Lead | "i am the", "i am a", "as a" |
| `_CLUB_PATTERN` | Coding Club, GDSC, NSS, E-Cell | "member", "joined", "part of" |
| `_SCHOLARSHIP_PATTERN` | NSP, TFW, DASA, Reliance | "scholarship", "fee", "category" |

If any facts are extracted:
```python
user_repo.update_user_memories(user_id, extracted)
```
This merges the new facts into the existing `memories` JSONB column in the `profiles` table.

---

### `get_student_memory_context(user_id) -> str`

Fetches stored memory facts and formats them as a system prompt block:

```
[PERSISTENT STUDENT PROFILE MEMORY — Learned Across Conversations]:
The active student has previously established the following context. Tailor answers accordingly:
• Program: BTECH
• Department: CSE
• Academic Year: 3rd Year
• Hostel: BH-4
• Room Number: 204
• Career Focus: Machine Learning
```

Injected into RAG system prompt on every query.

---

## Part 2: Chat History Compression

### `get_compressed_chat_history(chat_id, raw_history) -> Tuple[str, List]`

Called before building the RAG system prompt. Manages token budget for long conversations.

```
If len(raw_history) <= 6:
    → return ("", raw_history)  # No compression needed

Else:
    older_messages = raw_history[:-4]  # All but last 4 messages
    recent_messages = raw_history[-4:]  # Keep last 4 raw

    summary = _CHAT_SUMMARIES.get(chat_id, "")

    If no summary OR older_messages grew (> 4):
        → Summarize older turns via Groq LLM:
          "Condense this earlier campus chat dialogue into 1-2 sentence context summary"
          model: llama-3.1-8b-instant (fast, cheap)
          max_tokens: 80
        → Cache in _CHAT_SUMMARIES[chat_id]

    return (
        "[PREVIOUS CONVERSATION CONTEXT]: {summary}",
        recent_messages
    )
```

**Rolling summary cache:** In-memory dict `_CHAT_SUMMARIES` keyed by `chat_id`. Re-summarized when older messages grow beyond 4 turns.

**Design intent:** 
- Keeps LLM prompt under token limits for free-tier Groq usage
- Preserves most recent 4 messages raw (most contextually relevant)
- Older context compressed to 1-2 sentences

---

## Part 3: Knowledge Gap Tracking

### `record_unanswered_query(query, user_id, confidence, category)`

Called from `rag_service.py` when:
- `max_score < 0.025` (low retrieval confidence)
- Response is a fallback "I don't have that information" answer

Filters out casual greetings:
```python
casual = {"hi", "hello", "hey", "thanks", "thank you", "bye", "ok", "cool"}
```

Calls:
```python
gap_repo.log_knowledge_gap(query=query, user_id=user_id, confidence=confidence, category=category)
```

Inserted into `knowledge_gaps` table. Admins review via `GET /api/admin/knowledge-gaps`.

---

## Knowledge Gap Repository

**File:** `backend/app/repositories/knowledge_gap_repository.py`

| Function | Description |
|----------|-------------|
| `log_knowledge_gap(query, user_id, confidence, category)` | INSERT into knowledge_gaps |
| `get_all_gaps(status)` | Fetch all gaps by status (pending/resolved) |
| `get_gap_by_id(gap_id)` | Fetch single gap row |
| `resolve_gap(gap_id, status)` | Mark gap as resolved |
| `delete_gap(gap_id)` | Delete/dismiss a gap |

---

## How Memory Flows Through the System

```
User sends message
    │
    ├──► [Background] extract_and_save_user_facts(user_id, query)
    │       → regex extraction → user_repo.update_user_memories()
    │       (non-blocking, 0ms impact)
    │
    └──► RAG pipeline builds system prompt:
            get_student_memory_context(user_id)
                → user_repo.get_user_memories(user_id)
                → formatted memory block
            get_compressed_chat_history(chat_id, raw_history)
                → (summary_context, recent_4_messages)
            → Both injected into system prompt
```

---

## Memory Persistence

Student memory facts are stored in `profiles.memories` JSONB column. This persists across:
- Multiple chat sessions
- Browser refreshes
- Re-logins

Example stored memories:
```json
{
    "program": "BTECH",
    "department": "CSE",
    "academic_year": "3rd Year",
    "section_or_group": "Section B",
    "resident_type": "Hosteler",
    "hostel": "BH-4",
    "room_number": "204",
    "career_focus": "Machine Learning",
    "campus_role": "Class Representative",
    "dietary_preference": "Vegetarian"
}
```
