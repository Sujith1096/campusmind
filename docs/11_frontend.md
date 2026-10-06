# Frontend Architecture — Pages, Components, Hooks, API Layer

## Overview

The frontend is a React 18 SPA built with Vite. It uses React Router v6 for client-side routing and custom hooks for all state management. No external state library (Redux/Zustand) is used — all state lives in hooks.

---

## File Structure

```
frontend/src/
├── App.jsx              # Root router + AuthProvider
├── main.jsx             # ReactDOM.createRoot entry
├── index.css            # Global reset + font imports
├── api/
│   ├── client.js        # Base fetch + SSE client
│   ├── auth.js          # Auth API calls
│   ├── chat.js          # Chat API calls
│   ├── complaints.js    # Complaint API calls
│   └── notices.js       # Notification API calls
├── components/
│   ├── admin/           # Admin dashboard components
│   ├── auth/            # Student + admin login forms
│   ├── chat/            # Chat interface components
│   └── ui/              # Reusable UI primitives
├── hooks/               # Custom React hooks (all state logic)
├── pages/               # Page containers (thin wrappers)
└── styles/              # CSS files per feature area
```

---

## App.jsx — Router and Auth Context

**File:** `frontend/src/App.jsx`

### Route Structure
| Path | Component | Protection |
|------|-----------|-----------|
| `/` | ChatPage | Student JWT (user state) |
| `/auth` | AuthPage | Public (redirects if logged in) |
| `/admin/login` | AdminLoginPage | Public (redirects if admin logged in) |
| `/admin` | AdminPage | Admin token |
| `*` | Navigate to `/` | — |

### AuthProvider
Wraps the entire app. Provides `user`, `adminToken`, `login`, `logout`, `adminLogin`, `adminLogout` via React Context.

### Global Components
- `<Toaster>` from `sonner` — global toast notifications (top-right, dark theme, close button)

---

## Pages

### `AuthPage.jsx`

**File:** `frontend/src/pages/AuthPage.jsx`

Thin wrapper: renders `<Auth onAuthSuccess={handleAuthSuccess} />`.

### `AdminLoginPage.jsx`

**File:** `frontend/src/pages/AdminLoginPage.jsx`

Thin wrapper: renders `<AdminLogin onAdminSuccess={handleAdminSuccess} />`.

### `ChatPage.jsx`

**File:** `frontend/src/pages/ChatPage.jsx`

Main student interface. Orchestrates:
- `<Sidebar>` — chat session list + new chat button + notification bell
- `<MessageList>` — conversation messages
- Chat input form
- `<ComplaintBanner>` — shown after complaint filed
- `<MyComplaintsModal>` — complaint tracker modal
- `<NotificationDrawer>` — slide-in notifications

Uses hooks: `useChat`, `useComplaints`, `useNotifications`

**Key behaviors:**
- Auto-scrolls to newest message
- Streams tokens from SSE endpoint into message in real-time
- Shows typing indicator during streaming
- New chat starts with blank state

### `AdminPage.jsx`

**File:** `frontend/src/pages/AdminPage.jsx`

Full-featured admin dashboard with tabbed navigation:
- **Documents** → `<DocumentIngestion />`
- **Notices** → `<NoticeBroadcast />`
- **Complaints** → `<ComplaintManagement />`
- **Knowledge Insights** → `<KnowledgeInsights />`

---

## Components

### Auth Components

#### `Auth.jsx`

**File:** `frontend/src/components/auth/Auth.jsx`

Three-tab form: Login | Register | Forgot Password

**Login tab fields:**
- Identifier (email or username)
- Password

**Register tab fields:**
- Full Name
- Email (validated for @nits.ac.in on backend)
- Username
- Scholar ID (7 digits)
- Password

**Forgot Password:**
- Identifier → triggers reset email

#### `AdminLogin.jsx`

**File:** `frontend/src/components/auth/AdminLogin.jsx`

Simple form: Admin Username + Password → `POST /api/auth/admin/login`

---

### Chat Components

#### `Sidebar.jsx`

**File:** `frontend/src/components/chat/Sidebar.jsx`

- Lists all user's chat sessions (from `useChat`)
- "New Chat" button
- Notification bell icon with unread count badge
- Logout button
- Click on chat → `useChat.loadChat(chatId)`
- Delete chat button (with `<ConfirmDialog>`)

#### `MessageList.jsx`

**File:** `frontend/src/components/chat/MessageList.jsx`

Renders all messages in the conversation:
- User messages: right-aligned, styled differently
- Bot messages: left-aligned, supports Markdown rendering
- Streaming bot message: shows incrementally as tokens arrive
- Source chips: if sources returned, shows clickable document source tags
- Timestamps

#### `ComplaintBanner.jsx`

**File:** `frontend/src/components/chat/ComplaintBanner.jsx`

Shown in ChatPage when a complaint is filed during the session. Has button to open `<MyComplaintsModal>`.

#### `MyComplaintsModal.jsx`

**File:** `frontend/src/components/chat/MyComplaintsModal.jsx`

Modal showing student's own complaints:
- Status icon (🔴🟡🟢⚫)
- Title, category, vote count
- Complaint ID
- Date filed

Uses `useComplaints` hook.

#### `NotificationDrawer.jsx`

**File:** `frontend/src/components/chat/NotificationDrawer.jsx`

Slide-in drawer from the right:
- List of student notifications (newest first)
- Type icon (📝💰🏖️ etc.)
- Mark as read on click
- Mark all read button
- PDF notice: "View Document" button (opens `/api/documents/{filename}/view`)
- Unread dot indicator per notification

---

### Admin Components

#### `DocumentIngestion.jsx`

**File:** `frontend/src/components/admin/DocumentIngestion.jsx`

- Drag-and-drop PDF file selector
- Upload button → `POST /api/admin/upload`
- Shows result: chunks created, notifications sent, doc_type
- Lists all ingested documents (from `GET /api/admin/documents`)
- View PDF button (opens document viewer)
- Delete button (with confirmation dialog) → `DELETE /api/admin/documents/{filename}`

#### `NoticeBroadcast.jsx`

**File:** `frontend/src/components/admin/NoticeBroadcast.jsx`

- Title + multi-line content text form
- Post button → `POST /api/admin/notices`
- Shows result: students notified count, scholar IDs found/not found
- Lists all posted notices (from `GET /api/admin/notices-list`)
- Delete notice button → `DELETE /api/admin/notices/{notice_id}`

#### `ComplaintManagement.jsx`

**File:** `frontend/src/components/admin/ComplaintManagement.jsx`

- Filter bar: status (all/open/in_progress/resolved/dismissed) + category
- Complaint table: title, category, scope, location, student, vote count, status
- Status dropdown per complaint → `PATCH /api/admin/complaints/{id}/status`
- Sort by votes / date

#### `KnowledgeInsights.jsx`

**File:** `frontend/src/components/admin/KnowledgeInsights.jsx`

- Lists pending knowledge gaps (from `GET /api/admin/knowledge-gaps`)
- Each gap shows: student question, confidence score, user_id, date
- Approve button → opens answer form → `POST /api/admin/knowledge-gaps/{gap_id}/approve`
- Dismiss button → `DELETE /api/admin/knowledge-gaps/{gap_id}`

---

### UI Primitives (`components/ui/`)

| Component | Description |
|-----------|-------------|
| `Button.jsx` | Styled button with variants (primary, secondary, danger, ghost) |
| `ConfirmDialog.jsx` | Modal confirmation dialog with confirm/cancel |
| `Dialog.jsx` | Generic modal overlay |
| `Dropdown.jsx` | Select dropdown component |
| `Loader.jsx` | Animated loading spinner |
| `Skeleton.jsx` | Loading skeleton placeholder |
| `Toast.jsx` | Toast notification wrapper |

---

## Hooks

### `useAuth.jsx`

**File:** `frontend/src/hooks/useAuth.jsx`

Provides React Context for authentication state.

| Export | Type | Description |
|--------|------|-------------|
| `useAuth()` | Hook | Access auth context |
| `AuthProvider` | Component | Context provider (wraps App) |

**State:**
- `user` — student profile object or null
- `adminToken` — admin JWT string or null

**Functions:**
- `login(identifier, password)` → calls auth API → saves session to localStorage/sessionStorage
- `logout()` → clears all storage → sets user to null
- `register(...)` → calls signup API
- `forgotPassword(identifier)` → calls API
- `adminLogin(username, password)` → calls API → saves token
- `adminLogout()` → clears admin token

### `useChat.js`

**File:** `frontend/src/hooks/useChat.js`

**State:**
- `messages: []` — current conversation
- `chats: []` — all sessions for sidebar
- `currentChatId: null`
- `isLoading: false`

**Key Functions:**
- `sendMessage(query)` — SSE stream reader, appends tokens in real-time
- `loadChats()` — fetches session list
- `loadChat(chatId)` — loads message history
- `deleteChat(chatId)` — delete session
- `startNewChat()` — reset state

**SSE Reading Pattern:**
```javascript
const reader = response.body.getReader()
while (true) {
    const {done, value} = await reader.read()
    const chunk = decoder.decode(value)
    // Parse "data: {...}" lines
    const payload = JSON.parse(line.replace("data: ", ""))
    if (payload.token) appendToLastMessage(payload.token)
    if (payload.done) handleDone(payload)
}
```

### `useComplaints.js`

**File:** `frontend/src/hooks/useComplaints.js`

**State:**
- `complaints: []` — student's own complaints
- `isLoading: false`

**Functions:**
- `loadComplaints()` → GET `/api/complaints`
- `voteOnComplaint(id)` → POST `/api/complaints/{id}/vote`

### `useAdminComplaints.js`

**File:** `frontend/src/hooks/useAdminComplaints.js`

**State:**
- `complaints: []` — all system complaints
- `filters: {status, category}`
- `isLoading: false`

**Functions:**
- `loadComplaints(filters)` → GET `/api/admin/complaints?...`
- `updateStatus(id, status)` → PATCH `/api/admin/complaints/{id}/status`

### `useNotifications.js`

**File:** `frontend/src/hooks/useNotifications.js`

**State:**
- `notifications: []`
- `unreadCount: number` — computed from `notifications.filter(n => !n.is_read)`

**Functions:**
- `loadNotifications()` → GET `/api/notifications`
- `markRead(notifId)` → PATCH `/api/notifications/{id}/read`
- `markAllRead()` → PATCH `/api/notifications/read-all`

---

## API Layer

### `client.js` — Base Fetch Client

**File:** `frontend/src/api/client.js`

Two exported functions:

#### `apiClient(endpoint, options)`

Standard HTTP requests:
- Auto-detects student vs admin token from sessionStorage/localStorage
- Attaches `Authorization: Bearer {token}`
- Sets `Content-Type: application/json` for non-FormData requests
- Parses JSON response
- Throws error with `error.message`, `error.status`, `error.data` on non-2xx

#### `apiStreamClient(endpoint, options)`

For SSE streaming:
- Same auth handling
- Returns raw `Response` object (caller reads `response.body`)
- Does not parse body

### `auth.js`

| Function | Endpoint |
|----------|---------|
| `login(identifier, password)` | POST `/api/auth/login` |
| `register(name, email, username, scholar_id, password)` | POST `/api/auth/signup` |
| `forgotPassword(identifier)` | POST `/api/auth/forgot-password` |
| `resetPassword(token, password)` | POST `/api/auth/reset-password` |
| `adminLogin(username, password)` | POST `/api/auth/admin/login` |

### `chat.js`

| Function | Endpoint | Method |
|----------|---------|--------|
| `streamMessage(query, chatId)` | `/api/chat/stream` | POST → SSE |
| `sendMessage(query, chatId)` | `/api/chat` | POST |
| `getChats()` | `/api/chats` | GET |
| `getMessages(chatId)` | `/api/chats/{chatId}/messages` | GET |
| `deleteChat(chatId)` | `/api/chats/{chatId}` | DELETE |

### `complaints.js`

| Function | Endpoint | Method |
|----------|---------|--------|
| `getMyComplaints()` | `/api/complaints` | GET |
| `submitComplaint(data)` | `/api/complaints` | POST |
| `voteOnComplaint(id)` | `/api/complaints/{id}/vote` | POST |
| `getAllComplaints(filters)` | `/api/admin/complaints` | GET |
| `updateComplaintStatus(id, status)` | `/api/admin/complaints/{id}/status` | PATCH |

### `notices.js`

| Function | Endpoint | Method |
|----------|---------|--------|
| `getNotifications()` | `/api/notifications` | GET |
| `markNotificationRead(id)` | `/api/notifications/{id}/read` | PATCH |
| `markAllNotificationsRead()` | `/api/notifications/read-all` | PATCH |
| `uploadDocument(file)` | `/api/admin/upload` | POST (FormData) |
| `getDocuments()` | `/api/admin/documents` | GET |
| `deleteDocument(filename)` | `/api/admin/documents/{filename}` | DELETE |
| `postNotice(title, content)` | `/api/admin/notices` | POST |
| `getNoticesList()` | `/api/admin/notices-list` | GET |
| `deleteNotice(id)` | `/api/admin/notices/{id}` | DELETE |
| `getKnowledgeGaps()` | `/api/admin/knowledge-gaps` | GET |
| `approveGap(id, answer)` | `/api/admin/knowledge-gaps/{id}/approve` | POST |
| `dismissGap(id)` | `/api/admin/knowledge-gaps/{id}` | DELETE |

---

## Styling

| File | Purpose |
|------|---------|
| `styles/variables.css` | CSS custom properties (colors, spacing, radius, shadows) |
| `styles/chat.css` | Chat interface styles |
| `styles/auth.css` | Auth page styles |
| `styles/admin.css` | Admin dashboard styles |
| `index.css` | Global resets + Google Font imports |

All CSS uses the CSS custom property tokens defined in `variables.css` for consistent theming.
