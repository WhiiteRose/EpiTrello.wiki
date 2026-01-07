This page describes the Supabase database schema used by **EpiTrello**.

---

## 🧱 Tables Overview

We use **3 main tables**:
- `boards`
- `columns`
- `tasks`

The data model follows a classic Kanban structure:

`boards` → `columns` → `tasks`

---

## 📌 public.boards

**Purpose:** Stores user boards (Kanban containers).

**Columns**
- `id` *(PK, UUID)* — Board unique identifier  
- `created_at` *(timestamp)* — Creation date  
- `updated_at` *(timestamp)* — Last update date  
- `title` *(text)* — Board title  
- `description` *(text, nullable)* — Board description  
- `color` *(text)* — UI color (hex or token)  
- `user_id` *(text / uuid)* — Owner identifier (used by RLS)

**Notes**
- Each board belongs to **one user** (`user_id`).
- A board can contain **multiple columns**.

---

## 📌 public.columns

**Purpose:** Stores board columns (e.g., To do / In progress / Done).

**Columns**
- `id` *(PK, UUID)* — Column unique identifier  
- `created_at` *(timestamp)* — Creation date  
- `board_id` *(FK → boards.id)* — Parent board  
- `title` *(text)* — Column title  
- `sort_order` *(int)* — Ordering inside the board  
- `user_id` *(text / uuid)* — Owner identifier (used by RLS)

**Notes**
- Each column belongs to **one board** (`board_id`).
- Ordering is controlled through `sort_order`.

---

## 📌 public.tasks

**Purpose:** Stores tasks/cards displayed inside columns.

**Columns**
- `id` *(PK, UUID)* — Task unique identifier  
- `created_at` *(timestamp)* — Creation date  
- `title` *(text)* — Task title  
- `description` *(text, nullable)* — Task details  
- `assignee` *(text, nullable)* — Assigned user (free text for now)  
- `due_date` *(date/timestamp, nullable)* — Due date  
- `priority` *(text / int, nullable)* — Priority level  
- `sort_order` *(int)* — Ordering inside the column  
- `column_id` *(FK → columns.id)* — Parent column  

**Notes**
- Each task belongs to **one column** (`column_id`).
- Ordering is controlled through `sort_order`.

---

## 🔗 Relationships Summary

- `columns.board_id` → `boards.id`
- `tasks.column_id` → `columns.id`

This structure enables:
- Multi-board dashboard
- Kanban rendering per board
- Task move across columns (drag & drop)
