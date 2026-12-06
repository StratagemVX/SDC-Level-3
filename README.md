# ShadowComm Client Cipher UI (`SDC-Level-3`)

**React + TypeScript Cipher Messaging Interface with a Local Node.js JSON API.**

> **Status:** Active public repository (`npm run build`, `node --check server/index.js`, and desktop/mobile Playwright captures verified with `0` errors).

---

[View screenshots](#14-user-guide--screenshots) · [Run locally](#20-installation-development--deployment) · [Try the walkthrough](#23-evaluator-walkthrough--5-minute-demo-script)

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement & Motivation](#2-problem-statement--motivation)
3. [Proposed Solution & Objectives](#3-proposed-solution--objectives)
4. [Innovation & Product Differentiators](#4-innovation--product-differentiators)
5. [Scope & Functional / Nonfunctional Requirements](#5-scope--functional--nonfunctional-requirements)
6. [Requirements Traceability Matrix](#6-requirements-traceability-matrix)
7. [Complete Feature List & Routes](#7-complete-feature-list--routes)
8. [Technology Stack & Selection Rationale](#8-technology-stack--selection-rationale)
9. [System Architecture & Trust Boundaries](#9-system-architecture--trust-boundaries)
10. [Diagrams](#10-diagrams)
11. [Folder Structure & Module Descriptions](#11-folder-structure--module-descriptions)
12. [Core Algorithms & Cipher Workflow](#12-core-algorithms--cipher-workflow)
13. [Worked Examples & User Flow](#13-worked-examples--user-flow)
14. [User Guide & Screenshots](#14-user-guide--screenshots)
15. [Network, Runtime & Offline Behavior](#15-network-runtime--offline-behavior)
16. [API Reference & Data Store](#16-api-reference--data-store)
17. [Authentication, Authorization & Secret Management](#17-authentication-authorization--secret-management)
18. [Threat Model & Security Evidence](#18-threat-model--security-evidence)
19. [Privacy, Retention & Error Handling](#19-privacy-retention--error-handling)
20. [Installation, Development & Deployment](#20-installation-development--deployment)
21. [Testing & Measured Performance Results](#21-testing--measured-performance-results)
22. [Baseline vs. SDC-Level-3 Comparison](#22-baseline-vs-sdc-level-3-comparison)
23. [Evaluator Walkthrough & 5-Minute Demo Script](#23-evaluator-walkthrough--5-minute-demo-script)
24. [Evaluation Summary & Viva Notes](#24-evaluation-summary--viva-notes)
25. [Scalability & Future Use Cases](#25-scalability--future-use-cases)
26. [Limitations, Residual Risks & Troubleshooting](#26-limitations-residual-risks--troubleshooting)
27. [Contributing, License & Attribution](#27-contributing-license--attribution)

---

## 1. Executive Summary

`SDC-Level-3` is the client encryption and messaging web application for the ShadowComm initiative, pairing a React + TypeScript + Vite frontend (`src/`) with a local Node.js backend (`server/index.js`, `server/data.json`).

---

## 2. Problem Statement & Motivation

Demonstrates structured client-server cipher messaging workflows with separate landing, authentication, inbox, and dashboard views.

---

## 3. Proposed Solution & Objectives

1. Provide a multi-route React UI (`/`, `/login`, `/register`, `/inbox`, `/dashboard`).
2. Back messaging state with `server/index.js` and `server/data.json`.
3. Support one-command concurrent dev (`npm run dev`) and production (`npm run serve`) execution.

---

## 4. Innovation & Product Differentiators

- Unified `concurrently` dev runner and `npm run serve` production workflow bundling Vite + Node.js.

---

## 5. Scope & Functional / Nonfunctional Requirements

- **Functional:** 6 routes (`LandingPage`, `LoginPage`, `RegisterPage`, `InboxPage`, `DashboardPage`, `NotFound`).
- **Nonfunctional:** `0` console/page errors and `0` horizontal overflow at `1440px` and `390px`.

---

## 6. Requirements Traceability Matrix

| Req ID | Requirement | Module | Verification |
|---|---|---|---|
| `REQ-01` | Multi-route React UI | `src/App.tsx`, `src/pages/*` | `npm run build` passed (`8.55s`) |
| `REQ-02` | Node.js server & JSON store | `server/index.js`, `server/data.json` | `node --check server/index.js` passed (`0`) |
| `REQ-03` | Responsive desktop/mobile UI | `src/pages/LandingPage.tsx` | Playwright `1440px` & `390px` (`0` overflow) |

---

## 7. Complete Feature List & Routes

| Route | Component | Purpose |
|---|---|---|
| `/` & `/landing` | `src/pages/LandingPage.tsx` | Landing page |
| `/login` | `src/pages/LoginPage.tsx` | User login |
| `/register` | `src/pages/RegisterPage.tsx` | User registration |
| `/inbox` | `src/pages/InboxPage.tsx` | Message inbox |
| `/dashboard` | `src/pages/DashboardPage.tsx` | User dashboard |
| `*` | `src/pages/NotFound.tsx` | 404 fallback |

---

## 8. Technology Stack & Selection Rationale

React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Node.js (`server/index.js`), `concurrently`.

---

## 9. System Architecture & Trust Boundaries

Frontend communicates with `server/index.js`, which persists JSON records in `server/data.json`.

---

## 10. Diagrams

```mermaid
flowchart LR
  UI[React + Vite Client] --> API[Node.js server/index.js]
  API --> Store[(server/data.json)]
```

---

## 11. Folder Structure & Module Descriptions

```text
SDC-Level-3/
├── docs/screenshots/
│   ├── overview-desktop.png
│   └── overview-mobile-390.png
├── public/
├── server/
│   ├── data.json
│   └── index.js
├── src/
│   ├── components/
│   ├── pages/
│   ├── App.tsx
│   └── main.tsx
├── package.json
└── README.md
```

---

## 12. Core Algorithms & Cipher Workflow

Client-side cipher UI workflows coordinate with `server/index.js` endpoints; no formal cryptographic benchmark suite is included.

---

## 13. Worked Examples & User Flow

Users land on `/`, register or log in (`/register`, `/login`), and access `/inbox` and `/dashboard`.

---

## 14. User Guide & Screenshots

Start at `/landing`, then open `/register` or `/login`. With the local API running and a test account signed in, follow the interface to `/inbox` and `/dashboard`.

### Desktop Landing (`1440×900`)
![SDC-Level-3 Desktop](docs/screenshots/overview-desktop.png)
*Desktop view of `/` served via `vite preview`.*

### Mobile Landing (`390×844`)
![SDC-Level-3 Mobile](docs/screenshots/overview-mobile-390.png)
*Mobile (`390px`) responsive layout with `0` horizontal overflow.*

---

## 15. Network, Runtime & Offline Behavior

Requires `server/index.js` running for API/inbox persistence; no offline Service Worker is implemented.

---

## 16. API Reference & Data Store

Backed by `server/index.js` and `server/data.json` (flat-file JSON storage rather than an external SQL/NoSQL DB).

---

## 17. Authentication, Authorization & Secret Management

Application-level login/registration routes (`/login`, `/register`) backed by `server/index.js`.

---

## 18. Threat Model & Security Evidence

Intended for educational/demo use; flat-file `server/data.json` is not hardened for production multi-tenant deployment.

---

## 19. Privacy, Retention & Error Handling

Data is stored locally in `server/data.json` during local runs.

---

## 20. Installation, Development & Deployment

```bash
npm ci
npm run dev      # runs Vite + node server/index.js concurrently
npm run serve    # builds dist/ and runs node server/index.js
```

---

## 21. Testing & Measured Performance Results

- `npm ci` — **Passed**
- `npm run lint` — **Passed** (`0` errors, `9` warnings after fixing `react-hooks/rules-of-hooks` in `DashboardPage.tsx`, `no-control-regex` in `encryption.ts`, `AuthContext.tsx`, `tailwind.config.ts`, & UI types)
- `npm run build` — **Passed** (`8.02s`)
- `node --check server/index.js` — **Passed** (`0`)
- Playwright (`1440px` & `390px`) — **Passed** (`0` console errors, `0` page errors, `0` horizontal overflow)

---

## 22. Baseline vs. SDC-Level-3 Comparison

Replaces the archived `ShadowComm` namespace placeholder with an executable React + Node.js application.

---

## 23. Evaluator Walkthrough & 5-Minute Demo Script

1. Run `npm ci && npm run dev`.
2. Open `/` and navigate to `/register` or `/login`.
3. Explore `/inbox` and `/dashboard`.

---

## 24. Evaluation Summary & Viva Notes

Not applicable — no standalone viva document is included.

---

## 25. Scalability & Future Use Cases

`server/data.json` can be swapped for PostgreSQL or MongoDB for multi-instance deployment.

---

## 26. Limitations, Residual Risks & Troubleshooting

- Flat-file `server/data.json` storage is single-process only (`0` lint errors, `9` warnings).

---

## 27. Contributing, License & Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
