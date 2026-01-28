# ✅ Testing (Unit & Integration)

This page explains **why we test**, **what unit tests are**, and **how to run tests** in this project. 🧪✨

---

## 🎯 Why Testing Matters
- **Confidence**: fewer regressions when shipping new features.
- **Quality**: catch issues before production.
- **Speed**: safe refactoring and faster iteration.

---

## ✅ Unit Tests (Clear Explanation)

**Unit tests** are small, fast checks that validate **one piece of logic at a time**.  
They do **not** depend on external services (like APIs or real auth).  
Instead, they **mock** those services so we can focus on the behavior.

Think of a unit test as:
> “If I give this function/component X, does it always return/do Y?”

**Examples in this project:**
- `cn()` utility: does it merge CSS classes correctly?
- Theme context: does it toggle and persist dark/light mode?
- Plan context: does it correctly report free/pro status?
- Navbar: does it show the right buttons depending on route + auth state?

**Why it matters:**  
Unit tests make sure the **core building blocks** are stable. If a single block breaks, we know immediately.

---

## 🧩 Integration Tests

Integration tests validate **multiple pieces working together**.

Examples:
- Navbar + auth state
- Theme toggle + DOM changes
- Form input + state update + UI rendering

---

## ▶️ How to Run Tests

```bash
npm test
```

```bash
npm run test:watch
```

---

## 🧪 Current Tests

```
__tests__/
  utils.test.ts
  ThemeContext.test.tsx
  PlanContext.test.tsx
  navbar.test.tsx
```

---

## 🔐 Authentication in Tests

We **mock** `@clerk/nextjs` to simulate:
- signed-out users
- signed-in users
- user menu display

This keeps tests **fast, reliable, and independent** of external services.

---

## 🛡️ What We Already Cover

✅ Theme persistence and toggle  
✅ Plan status logic (free / pro)  
✅ Navbar display by route & auth state  
✅ Utility class merging

---

## 🚀 Next Ideas

- Add integration tests for dashboard and board pages  
- Add E2E tests (Playwright) for real browser flows  
- Add coverage reports  

---

Happy testing! ✅✨
