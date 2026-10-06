# Authentication Pipeline — Signup, Login, Password Reset

## Overview

Authentication uses Supabase Auth (email/password). Students register with NIT Silchar institutional emails (`@nits.ac.in`). The backend validates tokens via Supabase Auth's `get_user()` API.

Admin authentication uses a simple static secret token (no Supabase Auth).

---

## Files Involved

| File | Role |
|------|------|
| `backend/app/services/auth_service.py` | Auth business logic (signup, login, reset) |
| `backend/app/routers/auth.py` | REST endpoints |
| `backend/app/core/security.py` | JWT validation + admin token check |
| `backend/app/repositories/user_repository.py` | Profile lookups |
| `frontend/src/hooks/useAuth.jsx` | Auth state management + context |
| `frontend/src/components/auth/Auth.jsx` | Student login/signup form |
| `frontend/src/components/auth/AdminLogin.jsx` | Admin login form |
| `frontend/src/api/auth.js` | Frontend auth API calls |

---

## Student Signup — `sign_up()`

**File:** `backend/app/services/auth_service.py`
**Endpoint:** `POST /api/auth/signup`

### Validation (in order)
1. Email must have `@`
2. Email domain must be `nits.ac.in` or `*.nits.ac.in` (institutional restriction)
3. Password must be >= 6 characters
4. Scholar ID must match `^\d{7}$` (exactly 7 digits)
5. Username must be >= 3 chars and match `^[a-zA-Z0-9_]+$`

### Pre-flight DB checks (avoids Supabase trigger errors)
```python
user_repo.check_username_exists(username)   → raises ValueError if taken
user_repo.check_scholar_id_exists(scholar_id) → raises ValueError if registered
user_repo.check_email_exists(email)          → raises ValueError if registered
```

### Supabase Auth Call
```python
supabase.auth.sign_up({
    "email": email,
    "password": password,
    "options": {
        "data": {
            "name": name,
            "username": username,
            "scholar_id": scholar_id
        }
    }
})
```

Supabase triggers a database function to create a `profiles` row automatically from `auth.user.raw_user_meta_data`.

### Returns
```json
{ "message": "Sign up successful! Please check your email for confirmation." }
```

### Error Handling
- Duplicate key → `"An account with this username, email, or Scholar ID already exists."`
- Rate limit → `"Too many signup attempts. Please wait a few seconds."`

---

## Student Login — `login()`

**File:** `backend/app/services/auth_service.py`
**Endpoint:** `POST /api/auth/login`

Accepts either **email** or **username** as identifier.

```
1. If "@" not in identifier:
   email = user_repo.get_email_by_username(identifier)
   → raises ValueError("Username not found.") if not found

2. supabase.auth.sign_in_with_password({"email": email, "password": password})
   → raises Supabase exception on wrong password

3. user_repo.get_profile_by_id(user.id) → fetch profile row
```

### Returns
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

## Forgot Password — `forgot_password()`

**Endpoint:** `POST /api/auth/forgot-password`

Accepts email or username. Resolves username to email if needed.

```python
supabase.auth.reset_password_for_email(email, {
    "redirect_to": settings.FRONTEND_URL
})
```

Supabase sends a password reset email. Student clicks the link → redirected to frontend with reset token in URL hash.

Returns: `{"message": "Password reset email sent. Please check your inbox."}`

---

## Reset Password — `reset_password()`

**Endpoint:** `POST /api/auth/reset-password`

**Request body:**
```json
{
    "access_token": "token-from-email-link",
    "new_password": "newpass123"
}
```

```python
user_response = supabase.auth.get_user(access_token)
# Validates token
supabase.auth.admin.update_user_by_id(user_id, {"password": new_password})
```

Returns: `{"message": "Password has been reset successfully."}`

---

## Admin Login

**Endpoint:** `POST /api/auth/admin/login`
**File:** `backend/app/routers/auth.py`

**Request body:**
```json
{
    "username": "admin",
    "password": "admin_secret"
}
```

Directly compares against `settings.ADMIN_USERNAME` and `settings.ADMIN_SECRET`.

**Returns:**
```json
{ "token": "the_admin_secret_value" }
```

This token is stored in `sessionStorage` and sent as `Authorization: Bearer {token}` on all `/api/admin/*` requests. `require_admin()` dependency validates it.

---

## JWT Validation — `get_current_user()`

**File:** `backend/app/core/security.py`

Used as `Depends(get_current_user)` in all student-authenticated routes.

```python
token = authorization.split(" ")[1]  # "Bearer {token}"
user = supabase.auth.get_user(token)
# Returns Supabase User object with .id, .email, etc.
```

The JWT is issued by Supabase Auth. It expires per Supabase session settings. The frontend stores it in `localStorage` (`campusmind_session`) and `sessionStorage` (`sb-access-token`).

---

## Frontend Auth Flow

### `useAuth.jsx` — React Context + Hook

**File:** `frontend/src/hooks/useAuth.jsx`

Provides:
- `user` — student user object or null
- `adminToken` — admin token string or null
- `login(identifier, password)` — calls auth API, saves session
- `logout()` — clears storage, resets user
- `adminLogin(username, password)` — calls admin login API
- `adminLogout()` — clears admin token

**Session Persistence:**
- Student session: saved in `localStorage` as `campusmind_session` (survives refresh)
- Admin token: saved in `sessionStorage` as `campusmind_admin_token`

**Initialization (on mount):**
```javascript
const stored = localStorage.getItem('campusmind_session')
const session = JSON.parse(stored)
// Restore user from session.user
```

### `Auth.jsx` — Student Auth Form

**File:** `frontend/src/components/auth/Auth.jsx`

Tabs: Login | Register | Forgot Password

**Login tab:**
- Identifier (email or username)
- Password
- Calls `login()` from `useAuth`

**Register tab:**
- Name, Email, Username, Scholar ID, Password
- Calls `register()` from `useAuth`

**Forgot Password tab:**
- Email or username
- Calls `forgotPassword()` from `useAuth`

### `AdminLogin.jsx`

**File:** `frontend/src/components/auth/AdminLogin.jsx`

Simple username + password form.
On success → `adminLogin()` from `useAuth` → navigates to `/admin`.

---

## User Repository

**File:** `backend/app/repositories/user_repository.py`

| Function | Description |
|----------|-------------|
| `get_profile_by_id(user_id)` | Fetch profile row by UUID |
| `get_email_by_username(username)` | Resolve username → email for login |
| `check_username_exists(username)` | Pre-signup duplicate check |
| `check_scholar_id_exists(scholar_id)` | Pre-signup duplicate check |
| `check_email_exists(email)` | Pre-signup duplicate check |
| `get_profile_by_scholar_id(scholar_id)` | Telegram bot account linking |
| `get_profile_by_telegram_chat_id(chat_id)` | Telegram user lookup |
| `link_telegram_chat_id(user_id, chat_id)` | Save Telegram chat_id to profile |
| `get_all_student_profiles()` | Fetch all profiles for broadcast |
| `get_profiles_by_scholar_ids(ids)` | Batch fetch targeted profiles |
| `get_telegram_enabled_profiles(user_ids)` | Profiles with telegram_chat_id set |
| `update_user_memories(user_id, facts)` | Merge student profile memory facts |
| `get_user_memories(user_id)` | Fetch stored profile memory dict |

---

## Auth API Functions

**File:** `frontend/src/api/auth.js`

| Function | Endpoint | Method |
|----------|---------|--------|
| `login(identifier, password)` | `/api/auth/login` | POST |
| `register(name, email, username, scholar_id, password)` | `/api/auth/signup` | POST |
| `forgotPassword(identifier)` | `/api/auth/forgot-password` | POST |
| `resetPassword(token, newPassword)` | `/api/auth/reset-password` | POST |
| `adminLogin(username, password)` | `/api/auth/admin/login` | POST |

---

## Route Protection

**File:** `frontend/src/App.jsx`

```javascript
// Student protected route
<Route path="/" element={
    user ? <ChatPage /> : <Navigate to="/auth" />
} />

// Admin protected route
<Route path="/admin" element={
    adminToken ? <AdminPage /> : <Navigate to="/admin/login" />
} />
```

No JWT refresh logic implemented — Supabase tokens are long-lived by default. If token expires, user is redirected to `/auth`.
