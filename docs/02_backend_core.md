# Backend Core — Config, Security, Key Pool, Exceptions, Logger

## File Map

| File | Purpose |
|------|---------|
| `backend/main.py` | FastAPI app creation, lifespan, CORS, routers |
| `backend/app/core/config.py` | Centralized pydantic-settings configuration |
| `backend/app/core/security.py` | JWT validation + admin token auth |
| `backend/app/core/key_pool.py` | Multi-key failover pool for Gemini + Groq |
| `backend/app/core/exceptions.py` | Domain exception classes + global handlers |
| `backend/app/core/logger.py` | Centralized structured logger |
| `backend/app/core/deps.py` | Shared FastAPI dependency: fetch_profile |
| `backend/app/db/supabase.py` | Supabase client singleton |

---

## main.py — FastAPI Entry Point

**File:** `backend/main.py`

### Functions / Objects

#### `lifespan(app: FastAPI)` — async context manager
- Called on startup and shutdown
- **Startup:** calls `setup_webhook()` (student bot) and `setup_staff_webhook()` (staff bot)
- **Shutdown:** logs shutdown message

#### FastAPI App Instance
```
app = FastAPI(title="CampusMind API", version="2.0.0", lifespan=lifespan)
```

### Middleware Registration
- `CORSMiddleware` — allows FRONTEND_URL, localhost:5173, localhost:3000
- `app_exception_handler` — handles `AppException` subclasses (returns structured JSON)
- `validation_exception_handler` — handles Pydantic `RequestValidationError`
- `unhandled_exception_handler` — catches all other exceptions

### Router Registration
```
app.include_router(auth.router)        # /api/auth/*
app.include_router(chat.router)        # /api/chat/*, /api/chats/*
app.include_router(notices.router)     # /api/admin/*, /api/notifications/*
app.include_router(complaints.router)  # /api/complaints/*
app.include_router(webhooks.router)    # /webhook/*
```

---

## config.py — Centralized Settings

**File:** `backend/app/core/config.py`

### Class: `Settings(BaseSettings)`

Loads from `backend/.env`. All fields are validated at startup (pydantic-settings).

| Field | Type | Purpose |
|-------|------|---------|
| `SUPABASE_URL` | str | Supabase project URL |
| `SUPABASE_SERVICE_KEY` | str | Service-role DB key |
| `GROQ_API_KEY` | str | Primary Groq key |
| `GROQ_MODEL` | str | LLM model name |
| `GOOGLE_API_KEY` | str | Primary Gemini key |
| `GROQ_API_KEYS` | Optional[str] | Comma-separated extra Groq keys |
| `GOOGLE_API_KEYS` | Optional[str] | Comma-separated extra Gemini keys |
| `ADMIN_USERNAME` | str | Admin login username |
| `ADMIN_SECRET` | str | Admin login password |
| `FRONTEND_URL` | str | CORS + password reset redirect |
| `TELEGRAM_BOT_TOKEN` | Optional[str] | Student bot token |
| `TELEGRAM_WEBHOOK_URL` | Optional[str] | Student bot webhook |
| `STAFF_BOT_TOKEN` | Optional[str] | Staff bot token |
| `STAFF_BOT_WEBHOOK_URL` | Optional[str] | Staff bot webhook |

### Properties

#### `groq_keys -> list[str]`
Returns deduplicated list of all Groq API keys by combining `GROQ_API_KEYS` (comma-split) and `GROQ_API_KEY`.

#### `google_keys -> list[str]`
Returns deduplicated list of all Google Gemini API keys.

### Singleton
```python
settings = Settings()   # Global instance used across entire backend
```

---

## key_pool.py — Multi-Key API Pool

**File:** `backend/app/core/key_pool.py`

Manages automatic failover across multiple Gemini and Groq API keys on rate-limit (429), unauthorized (401), or quota exhaustion errors.

### Class: `GeminiKeyPool`

| Method | Description |
|--------|-------------|
| `get_current_key()` | Returns the currently active API key by index |
| `rotate_key()` | Advances index to next key and logs the rotation |
| `get_embedding(text)` | Sync: calls Gemini Embedding-2 API with 1536-dim output, auto-rotates on error |
| `get_embedding_async(text)` | Async version using `httpx.AsyncClient` |

**Retry logic:** `total_attempts = len(keys) * max_retries_per_key`. Rotates key on HTTP 401/403/429 or `RESOURCE_EXHAUSTED` in response body.

### Class: `GroqKeyPool`

| Method | Description |
|--------|-------------|
| `get_current_client()` | Returns a `Groq` sync client for current key |
| `get_current_async_client()` | Returns an `AsyncGroq` async client |
| `rotate_key()` | Advances to next key |
| `chat_completion(**kwargs)` | Sync completion with auto-rotate on rate limits |
| `async_chat_completion_stream(**kwargs)` | Async generator yielding SSE chunks, auto-rotates on error |

### Global Singletons
```python
gemini_pool = GeminiKeyPool()
groq_pool   = GroqKeyPool()
```

---

## security.py — JWT + Admin Auth

**File:** `backend/app/core/security.py`

### Dependencies (used in routers with `Depends(...)`)

#### `get_current_user(authorization: str = Header(...))`
- Extracts Bearer token from Authorization header
- Calls `supabase.auth.get_user(token)` to validate JWT
- Returns Supabase `User` object on success
- Raises `UnauthorizedException` on missing/invalid token

#### `require_admin(authorization: str = Header(...))`
- Checks Bearer token against `settings.ADMIN_SECRET`
- Returns `True` on match
- Raises `UnauthorizedException` if token does not match

---

## exceptions.py — Domain Exceptions

**File:** `backend/app/core/exceptions.py`

### Base Class: `AppException(HTTPException)`
All domain exceptions inherit from this. Adds a structured JSON body.

### Exception Subclasses

| Class | HTTP Status | Usage |
|-------|------------|-------|
| `NotFoundException` | 404 | Resource not found |
| `ValidationException` | 422 | Bad request data |
| `ForbiddenException` | 403 | Access denied / IDOR |
| `UnauthorizedException` | 401 | Missing/invalid auth |
| `ConflictException` | 409 | Duplicate resource |
| `InternalServerErrorException` | 500 | Unexpected failures |

### Exception Handlers (registered in main.py)

#### `app_exception_handler(request, exc: AppException)`
Returns JSON: `{"error": exc.detail, "status_code": exc.status_code}`

#### `validation_exception_handler(request, exc: RequestValidationError)`
Returns 422 with first validation error message.

#### `unhandled_exception_handler(request, exc: Exception)`
Returns 500: `{"error": "An unexpected server error occurred."}`

---

## deps.py — Shared Dependencies

**File:** `backend/app/core/deps.py`

#### `fetch_profile(user_id: str) -> dict`
Async function that fetches user profile row from Supabase `profiles` table via `user_repository.get_profile_by_id()`. Used as a parameter in route handlers after `get_current_user`.

---

## logger.py — Centralized Logger

**File:** `backend/app/core/logger.py`

Creates a named Python logger `campusmind` at INFO level. All services use:
```python
from app.core.logger import logger
logger.info("...")
logger.warning("...")
logger.error("...")
```

---

## supabase.py — DB Client

**File:** `backend/app/db/supabase.py`

Creates and exports the global Supabase client:
```python
supabase = create_client(settings.SUPABASE_URL, settings.SUPABASE_SERVICE_KEY)
```

The service-role key bypasses Row-Level Security (RLS), giving full read/write access needed for the backend operations.
