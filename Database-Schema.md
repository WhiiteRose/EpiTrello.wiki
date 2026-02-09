# 🗄️ Database Schema - EpiTrello

This page describes the Supabase database schema used by **EpiTrello**.

---

## 🧱 Tables Overview

We use **4 main tables** in public schema:
- `boards`
- `columns`
- `tasks`
- `board_members`

The data model follows a hierarchical Kanban structure:

`boards` → `columns` → `tasks`
And `boards` ↔ `board_members` for collaboration.

---

## 📌 public.boards

**Purpose:** Stores user boards (Kanban containers).

**Columns**
- `id` *(PK, UUID)* — Board unique identifier  
- `created_at` *(timestamp)* — Creation date  
- `updated_at` *(timestamp)* — Last update date  
- `title` *(text)* — Board title  
- `description` *(text, nullable)* — Board description  
- `color` *(text)* — UI color (hex or CSS class/token)  
- `user_id` *(text)* — Owner/Creator identifier (Clerk User ID)

**Notes**
- Each board belongs to **one owner** (`user_id`).
- Real-time updates are enabled for this table.

---

## 📌 public.columns

**Purpose:** Stores board columns (e.g., To do / In progress / Done).

**Columns**
- `id` *(PK, UUID)* — Column unique identifier  
- `created_at` *(timestamp)* — Creation date  
- `board_id` *(FK → boards.id)* — Parent board  
- `title` *(text)* — Column title  
- `sort_order` *(int)* — Ordering inside the board  
- `user_id` *(text)* — Owner identifier (Clerk User ID)

**Notes**
- Each column belongs to **one board** (`board_id`).
- `sort_order` is 0-indexed.

---

## 📌 public.tasks

**Purpose:** Stores tasks/cards displayed inside columns.

**Columns**
- `id` *(PK, UUID)* — Task unique identifier  
- `created_at` *(timestamp)* — Creation date  
- `title` *(text)* — Task title  
- `description` *(text, nullable)* — Task details  
- `assignee` *(text, nullable)* — Assigned user ID (Clerk User ID)  
- `due_date` *(timestamp, nullable)* — Due date  
- `priority` *(text)* — Priority level: `low`, `medium`, `high`  
- `sort_order` *(int)* — Ordering inside the column  
- `column_id` *(FK → columns.id)* — Parent column  
- `attachment_url` *(text, nullable)* — URL to attached file

**Notes**
- Each task belongs to **one column** (`column_id`).
- Priority defaults to `medium`.

---

## 📌 public.board_members

**Purpose:** Manages access control and collaboration for boards.

**Columns**
- `id` *(PK, UUID)* — Record unique identifier  
- `board_id` *(FK → boards.id)* — Target board  
- `user_id` *(text, nullable)* — Internal reference to user
- `external_user_id` *(text, nullable)* — Clerk User ID
- `user_email` *(text, nullable)* — Invited user email
- `role` *(text)* — `owner` or `member`
- `created_at` *(timestamp)* — Membership date

---

## 👤 User Management

User data (usernames, avatars, emails) is managed via **Clerk**. 
The database stores the Clerk `user_id` in fields like `user_id`, `assignee`, and `external_user_id`.

---

## 🔗 Relationships Summary

- `columns.board_id` → `boards.id` (Many-to-One)
- `tasks.column_id` → `columns.id` (Many-to-One)
- `board_members.board_id` → `boards.id` (Many-to-Many via members)

This structure enables:
- Multi-board dashboard
- Collaborative access per board
- Task move across columns (drag & drop)
