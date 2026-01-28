# 🔐 RLS Policies & Security

This page explains how we secure data access in **EpiTrello** using **Supabase Row Level Security (RLS)** and how it integrates with **Clerk authentication**.

✅ Goal: **users can only access the data they own or the boards they are members of**.

---

## 🧭 Overview

We use:
- 🧑‍💻 **Clerk** for authentication (user identity)
- 🗄️ **Supabase** for database + authorization
- 🛡️ **Row Level Security (RLS)** to enforce access rules at the database level

With RLS enabled on our core tables, we ensure that:
- 🚫 unauthenticated users can’t access private data
- 👤 authenticated users can only access their own resources
- 🤝 invited members can access shared boards (collaboration)

---

## ✅ Core Security Principles

### 1) 🚫 Deny by default
- RLS is enabled on every sensitive table.
- If no policy allows an action, **it’s blocked automatically**.

### 2) 🧱 Database is the source of truth
- Even if the UI makes a mistake, **the database still enforces permissions**.

### 3) 🎯 Least privilege
- The client uses the **anonymous key** only (RLS enforced).
- Elevated access (service role) is **never exposed** to the browser.

---

## 🔄 Auth model (Clerk → Supabase)

We rely on the authenticated user identity to enforce rules.

Flow (high level):
1. 🔑 User signs in with **Clerk**
2. 🪪 The app retrieves the authenticated identity/session
3. 🛡️ Supabase RLS policies check if the user is allowed to read/write data

💡 In practice: every policy asks:
> “Is the current user the **owner** of this board, or a **member** of it?”

---

## 🧩 Data Model (High Level)

Main tables involved in access control:

- 🧷 `boards`
- 📌 `columns`
- ✅ `tasks`
- 👥 `board_members` (membership / invitations)

### 🏷️ Ownership & membership
- A **board** has an `owner_id`
- A board can have multiple **members** via `board_members`
- `columns` and `tasks` are linked to a board (directly or indirectly)

This creates a clean **security boundary**: everything is scoped to a board.

---

## 🔒 RLS Enabled Tables

RLS is enabled on:
- 🧷 `boards`
- 📌 `columns`
- ✅ `tasks`
- 👥 `board_members`

⚠️ Rule of thumb:
> If you add a new table containing user-scoped or board-scoped data, **enable RLS by default** ✅

---

## 🛡️ Policy Rules (Expected Behavior)

### 🧷 Boards
Users can:
- 👀 **SELECT** boards they **own** OR boards where they are **members**
- ➕ **INSERT** boards only for themselves (owner = current user)
- ✏️ **UPDATE / 🗑️ DELETE** boards only if they are the **owner**

---

### 👥 Board Members (Invites / Members)
Users can:
- 👀 **SELECT** membership rows for boards they can access
- ➕ **INSERT** (invite/add) members only if they are the **board owner**
- 🗑️ **DELETE** (remove) members only if they are the **board owner**
- 🔁 (optional) members can remove themselves depending on product rules

---

### 📌 Columns
Users can:
- 👀 **SELECT** columns only if they can access the parent board
- ➕ **INSERT / ✏️ UPDATE / 🗑️ DELETE** columns based on collaboration rules:
  - 🔒 Owner-only editing **or**
  - 🤝 Member editing (if enabled)

---

### ✅ Tasks
Users can:
- 👀 **SELECT** tasks only if they can access the parent board
- ➕ **INSERT / ✏️ UPDATE / 🗑️ DELETE** tasks if they have the right board permissions

🤝 Collaboration note:
- If members are allowed to edit tasks, permissions are scoped to **membership**
- If only owners can edit, permissions are scoped to **ownership**

---

## 🧱 Security Boundaries

### 💻 Client-side
- We never trust the frontend for authorization.
- The UI can hide buttons, but **RLS is the real security layer** 🛡️

### 🖥️ Server-side actions (if used)
If we implement server-only operations (Next.js Server Actions / API routes):
- 🔐 never expose privileged keys to the client
- ✅ validate every sensitive action (owner checks, membership checks, etc.)

---

## 🔑 Environment & Secrets

### 🗄️ Supabase keys
- 🌍 Client uses `SUPABASE_ANON_KEY` ✅ (RLS enforced)
- 🧨 Server-only (if needed) uses `SUPABASE_SERVICE_ROLE_KEY`  
  🚫 **Never** exposed to the browser.

### 🧾 Clerk keys
- Public keys for client-side auth
- Secret key for server-only operations

---

## 🧪 Testing / Verification Checklist ✅

We validate RLS behavior with real scenarios:

- [ ] 🚫 User cannot access boards they do not own and are not a member of
- [ ] 👑 Owner can create/update/delete their boards
- [ ] 🤝 Invited member can view shared board content (columns/tasks)
- [ ] 📴 Removed member instantly loses access
- [ ] 🧱 Unauthorized calls fail (permission denied)
- [ ] 🔗 Tasks/columns cannot be accessed without board access

---

## ⚠️ Common Pitfalls

- ❌ Forgetting to enable RLS on a new table
- ❌ Writing a policy that allows `SELECT` too broadly
- ❌ Missing joins between `tasks/columns` and the board access rules
- ❌ Using a service role key client-side (must never happen 🚫)

---

## ✅ Summary

- 🛡️ Security is enforced with **Supabase RLS** on all core tables.
- 🧷 Access is determined by **board ownership** and **board membership**.
- 🔑 The client uses the **anon key**, so RLS is always enforced.
- 🖥️ Any elevated server-side access stays server-only and is validated.

✨ This guarantees strong, consistent permissions across the whole app.
