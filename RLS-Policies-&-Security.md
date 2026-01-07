This page describes how **Row Level Security (RLS)** is used in Supabase to protect user data.

---

## ✅ RLS Goals

- Ensure each user can only access **their own boards, columns, and tasks**
- Prevent cross-user reads/writes at the **database level**
- Reduce security risks even if the frontend contains bugs

---

## 🔐 Policy Strategy

RLS is enabled for:
- `public.boards`
- `public.columns`
- `public.tasks`

For each table, we created 4 policies:
- **SELECT** → Users can view their own rows
- **INSERT** → Users can create rows tied to their account
- **UPDATE** → Users can edit their own rows
- **DELETE** → Users can delete their own rows

---

## 🧩 Boards Policies (public.boards)

**Rule:** A user can only access rows where:
- `requesting_user_id() = user_id`

### Policies
- ✅ Users can view their own boards *(SELECT)*
- ✅ Users can insert their own boards *(INSERT)*
- ✅ Users can update their own boards *(UPDATE)*
- ✅ Users can delete their own boards *(DELETE)*

**Example condition**
```sql
(requesting_user_id() = user_id)
