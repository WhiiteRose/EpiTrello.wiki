# CI/CD

This page describes our CI/CD pipeline, which helps us keep the codebase clean, prevent regressions, and automate deployments.

Our CI/CD is based on:
- **GitHub Actions** for automated checks (**Lint** + **Build**).
- **Vercel** for **deployments** (Preview + Production) connected to our GitHub repository.

---

## Goals

- Prevent merging code that fails linting or breaks the build.
- Validate every Pull Request with automated checks.
- Automatically deploy the app via Vercel (preview environments + production).

---

## Workflow 1 — Lint (GitHub Actions)

### Purpose
Ensures code quality and consistency by running:
- ESLint rules
- TypeScript-related checks (depending on the configuration)
- general project style / best practices

### When does it run?
- On every **push**
- On every **Pull Request** targeting the main branch

### What it does
- Installs dependencies
- Runs the lint command (e.g. `next lint`)

### Expected result
- ✅ If lint passes, the PR can move forward (reviews + other checks)
- ❌ If lint fails, it must be fixed before merging

---

## Workflow 2 — Build (GitHub Actions)

### Purpose
Ensures the application compiles correctly and a deployable build can be produced.

### When does it run?
- On every **push**
- On every **Pull Request** targeting the main branch

### What it does
- Installs dependencies
- Builds the app (e.g. `next build`)

### Expected result
- ✅ If the build passes, the risk of production breakage is significantly reduced
- ❌ If the build fails, the PR should not be merged

> Note: The build step also catches many Next.js and TypeScript issues early (imports, routing errors, incompatible server/client usage, etc.).

---

## Deployment — Vercel

### Purpose
Vercel is connected to our GitHub repository and automatically manages:
- **Preview Deployments** for each Pull Request
- **Production Deployments** when changes are merged into the main branch

### Preview Deployments (Pull Requests)
- For each PR, Vercel generates a preview URL.
- Allows UI/UX testing before merging.
- Useful for product validation and visual review.

### Production Deployment (Main branch)
- When a PR is merged into `main`, Vercel automatically deploys to production.
- The live application is updated without manual steps.

---

## Recommended merge policy

To keep a reliable workflow:
- Every PR must pass **Lint** and **Build** ✅
- At least one approval is required before merging
- No merge if any check is failing ❌

---

## Environment Variables (CI & Vercel)

GitHub Actions workflows can run without secrets if we only perform lint/build.
Vercel deployments require environment variables for:
- **Clerk**
- **Supabase**
- (optional) **Stripe**

Environment variables are configured in the Vercel dashboard per environment:
- `Development`
- `Preview`
- `Production`

---

## Summary

- **GitHub Actions**
  - ✅ Lint: enforces code quality and consistency
  - ✅ Build: ensures the app compiles and is deployable
- **Vercel**
  - ✅ Preview deployment for each PR
  - ✅ Production deployment on merge to `main`

This pipeline lets us ship quickly while maintaining a solid level of quality and stability.
