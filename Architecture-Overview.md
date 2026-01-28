# 🏗️ Architecture Overview

This page describes the high-level architecture of **EpiTrello**, the main building blocks of the system, and how data flows between them.

> **Goal:** keep the architecture simple, scalable, and secure while delivering a smooth real-time collaborative Kanban experience.

---

## 1) High-level system design 🧭

EpiTrello is a modern web application built with:

- **Frontend:** Next.js (React) + TypeScript + TailwindCSS + shadcn/ui
- **Auth:** Clerk (sessions, user identity)
- **Database & Realtime:** Supabase (PostgreSQL, Realtime, Storage if used)
- **Deployment:** Vercel (recommended) or Docker (self-hosted)
- **CI/CD:** GitHub Actions (lint / build / tests) + Vercel deployment
- **Local dev:** Docker (Dockerfile + docker-compose)

### Component diagram (logical) 🧱

- **Client (Browser)**
  - UI pages/components (Boards, Lists, Cards, Settings)
  - Calls internal API routes / server actions
  - Subscribes to realtime updates (if enabled)

- **Next.js App**
  - Server-side rendering / server actions
  - Auth verification (via Clerk)
  - Data access layer (Supabase client)
  - Optional API routes for specific operations

- **Supabase**
  - PostgreSQL database (boards/lists/cards/memberships)
  - Row Level Security (RLS) policies (access control)
  - Realtime (broadcast DB changes to clients)

---

## 2) Main modules 🧩

### Frontend (Next.js)
- **Pages / Routes**
  - Authentication pages (Clerk)
  - Dashboard (boards list)
  - Board page (lists + cards + realtime updates)
  - Settings / Profile (optional)
- **UI Layer**
  - shadcn/ui components + Tailwind utilities
  - Reusable components (BoardHeader, Column, Card, MemberList, InviteModal...)
- **State management**
  - Local UI state (React hooks)
  - Server state via fetch/server actions (and optional caching)

### Authentication (Clerk)
- Handles:
  - Sign in / sign up
  - User sessions (JWT/cookies)
  - User identity in requests
- The app uses Clerk identity to map actions to the correct user in the database.

### Backend logic (Next.js server)
- Validates user session (Clerk)
- Enforces authorization rules at **two levels**:
  1. App-level checks (UX + logic)
  2. Database-level checks via **Supabase RLS** (source of truth)

### Database (Supabase Postgres)
- Stores all core entities:
  - Boards, columns/lists, cards/tasks
  - Memberships (roles & permissions)
  - Invitations (optional, depending on implementation)
- Uses constraints & indexing for performance and consistency.

---

## 3) Data model (conceptual) 🗂️

> This is a conceptual view. Exact table/column names may differ.

### Entities
- **User**
  - Managed by Clerk
  - Stored/linked in DB via `clerk_user_id` (or similar)

- **Board**
  - `id`, `name`, `owner_id`, `created_at`
  - Contains multiple lists/columns
  - Has members (collaboration)

- **BoardMember**
  - `board_id`, `user_id`, `role` (e.g., `owner`, `admin`, `member`)
  - Defines who can access / edit the board

- **Column/List**
  - `id`, `board_id`, `title`, `position`

- **Card/Task**
  - `id`, `column_id`, `title`, `description`, `position`, `labels`, `due_date` (optional)

### Relationships
- A **Board** has many **Columns**
- A **Column** has many **Cards**
- A **Board** has many **Members** through **BoardMember**

---

## 4) Request & auth flow 🔐

### Typical read flow
1. User opens the app.
2. Clerk establishes a session (cookie/JWT).
3. Next.js server validates the session.
4. The app queries Supabase using the authenticated context.
5. Supabase **RLS** verifies access and returns only authorized rows.

### Typical write flow (create/update/delete)
1. User performs an action (create card, rename column, invite member...).
2. Next.js server action/API route validates the session.
3. The server calls Supabase to perform the mutation.
4. Supabase applies **RLS** and constraints.
5. On success, UI refreshes and/or realtime pushes changes to collaborators.

---

## 5) Realtime collaboration (if enabled) ⚡

EpiTrello can support collaborative updates using Supabase Realtime:

- Clients subscribe to changes for a specific board scope
- When a card/list/board updates, Supabase broadcasts events
- Other clients receive updates and refresh local state

**Notes / common patterns**
- Prefer scoping channels per board (avoid global subscriptions)
- Debounce reorder operations to reduce event spam
- Use optimistic UI carefully (rollback on errors)

---

## 6) Security model 🛡️

Security relies on **defense in depth**:

### App-level checks
- Prevent showing actions the user cannot do
- Validate inputs on the server (types, required fields, length)

### Database-level enforcement (RLS)
- RLS is the **source of truth**
- Policies typically enforce:
  - Members can read board content
  - Only authorized roles can write/update/delete
  - Ownership rules for sensitive operations (board deletion, member removal, etc.)

### Common permission rules (example)
- **Owner/Admin**
  - Full read/write on board content
  - Manage members/invites
- **Member**
  - Read/write on cards & columns
  - No member management (depending on your design)

---

## 7) Deployment & environments 🚀

- **Vercel** hosts the Next.js application
- **Supabase** hosts the database & realtime
- **Clerk** hosts auth & user management
- **Docker** can be used for local dev or self-hosted deployment

### Environment variables (example)
- Clerk keys (publishable/secret)
- Supabase URL + anon key (and service role key only if needed server-side)
- Optional Stripe keys (if billing is enabled)

> Keep secrets in Vercel / GitHub secrets. Never commit them.

---

## 8) Observability & quality 🔎

- **CI pipeline**
  - Lint
  - Build
  - Tests (unit/integration as applicable)

- **Error handling**
  - Server actions return clear errors
  - UI shows actionable feedback (toasts, dialogs)

- **Performance**
  - Use indexes on foreign keys (`board_id`, `column_id`, `user_id`)
  - Paginate or lazy-load if boards/cards become large
  - Avoid heavy realtime subscriptions when not needed

---

## 9) Future evolution 🔮

Potential scalable improvements:
- Role-based permission matrix (fine-grained permissions)
- Activity log (auditing board changes)
- Board templates and advanced labels
- File attachments (Supabase Storage)
- Offline-first / conflict resolution strategies for reordering

---

## Appendix: Architecture principles ✅

- ✅ **Simple over clever**
- ✅ **RLS as the source of truth**
- ✅ **Small, reusable UI components**
- ✅ **Server-side validation for every write**
- ✅ **Realtime only where it adds real value**
