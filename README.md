# ShadowComm Client Cipher UI (`SDC-Level-3`)

A React + TypeScript + Vite web interface paired with a lightweight Node.js backend (`server/index.js`, `server/data.json`) for cipher messaging, inbox workflows, and dashboard views.

> **Status:** Full-stack Vite + Node.js application (`npm run build` and `node --check server/index.js` verified passing).

---

## Table of Contents

- [Overview](#overview)
- [Implemented Routes](#implemented-routes)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Setup & Run](#setup--run)
- [Verification](#verification)
- [Attribution](#attribution)

---

## Overview

`SDC-Level-3` provides the client-side encryption/messaging interface (`src/`) alongside a local Node.js server (`server/index.js`) with JSON persistence (`server/data.json`), runnable concurrently in development via `npm run dev` or in production via `npm run serve`.

---

## Implemented Routes

| Route | Component | Purpose |
|---|---|---|
| `/` | `src/pages/LandingPage.tsx` | Landing page |
| `/landing` | `src/pages/LandingPage.tsx` | Landing page alias |
| `/login` | `src/pages/LoginPage.tsx` | User login |
| `/register` | `src/pages/RegisterPage.tsx` | User registration |
| `/inbox` | `src/pages/InboxPage.tsx` | Encrypted message inbox |
| `/dashboard` | `src/pages/DashboardPage.tsx` | User dashboard |
| `*` | `src/pages/NotFound.tsx` | 404 fallback page |

---

## Architecture

```mermaid
flowchart LR
  UI[React + Vite Client] --> API[Node.js Server server/index.js]
  API --> Store[(server/data.json)]
```

---

## Project Structure

```text
SDC-Level-3/
├── public/
├── server/
│   ├── data.json
│   └── index.js
├── src/
│   ├── components/
│   ├── pages/          # LandingPage, LoginPage, RegisterPage, InboxPage, DashboardPage, NotFound
│   ├── App.tsx
│   └── main.tsx
├── package.json
└── README.md
```

---

## Setup & Run

```bash
npm ci
# Development (Vite + Node server concurrently)
npm run dev

# Production build + serve
npm run serve
```

---

## Verification

Verified on Node `v22.14.0`:
- `npm ci` — **Passed**
- `npm run build` — **Passed** (`dist/` built in `8.55s`)
- `node --check server/index.js` — **Passed** (exit code `0`)
- `npm run lint` — **Pre-existing failure** (`8` errors, `9` warnings, including `@typescript-eslint/no-require-imports` in `tailwind.config.ts`)

---

## Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
