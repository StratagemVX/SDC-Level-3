# Shadow Message Cipher — Zero-Knowledge Ephemeral Messaging & Encrypted Vault

> A zero-knowledge, ephemeral communication platform engineered with client-side AES-256 encryption, real-time Socket.IO presence, in-browser voice recording, webcam snapshot capture, encrypted file transfers, and burn-after-reading TTL incineration.

[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-blue.svg)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18.3-61DAFB.svg)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5.4-646CFF.svg)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-3.4-38B2AC.svg)](https://tailwindcss.com/)
[![Express](https://img.shields.io/badge/Express-5.2-000000.svg)](https://expressjs.com/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8-010101.svg)](https://socket.io/)

---

## Table of Contents

- [Executive Overview](#executive-overview)
- [Visual Walkthrough & Screenshots](#visual-walkthrough--screenshots)
- [Core Capabilities & Features](#core-capabilities--features)
- [Threat Model & Security Posture](#threat-model--security-posture)
- [System Architecture](#system-architecture)
- [Application Workflow](#application-workflow)
- [Tech Stack & Directory Structure](#tech-stack--directory-structure)
- [API & Real-Time Event Reference](#api--real-time-event-reference)
- [Setup & Local Development](#setup--local-development)
- [Environment Configuration](#environment-configuration)
- [Verification, Build & Production Serve](#verification-build--production-serve)
- [Contributor Attribution](#contributor-attribution)

---

## Executive Overview

**Shadow Message Cipher (`SDC-Level-3`)** is a privacy-first messaging and encrypted payload relay application designed to protect confidential communications against eavesdropping, unauthorized server inspection, and persistent forensic recovery.

All sensitive payloads—including text notes, webcam snapshots, recorded voice memos, and file attachments—are encrypted **entirely inside the sender's browser** using a user-supplied cipher key before transmission. The Node.js/Express relay server stores only ciphertext, a SHA-256 verification hash of the secret key, and a Time-To-Live (TTL) expiration timestamp. Plaintext data and raw encryption keys never touch the network or server storage.

---

## Visual Walkthrough & Screenshots

### 1. Landing Terminal (`/` — `SYSTEM.OPS.SHADOW_CIPHER`)
The entry portal introduces the platform's three core security pillars (**01. Encryption**, **02. Ephemeral**, **03. Zero_Trust**) and provides immediate navigation to operative registration (`INITIALIZE_LINK`) or authentication (`AUTH_LOGIN`).

![Landing Page](docs/screenshots/landing.png)

---

### 2. Operative Registration (`/register` — `INIT_OPERATIVE`)
New operatives register a unique `AGENT_ID` and passphrase. Credentials are hashed server-side using `bcryptjs` (10 salt rounds) before persistence—no plaintext passwords are ever stored.

![Register Page](docs/screenshots/register.png)

---

### 3. Authentication Handshake (`/login` — `AUTH_PROTOCOL`)
Existing operatives authenticate with their `AGENT_ID` and passphrase to establish a local session and connect to the real-time Socket.IO presence mesh.

![Login Page](docs/screenshots/login.png)

---

### 4. Operative Dashboard (`/dashboard` — `ACTIVE_LINKS`)
Once authenticated, operatives see the live **Active Links** sidebar with real-time online presence indicators and Agent ID search (`PING`). Selecting an operative opens a dedicated encrypted channel.

![Operative Dashboard](docs/screenshots/dashboard.png)

---

### 5. Encrypted Channel, Cipher Composer & Burn-on-Read Vault
Inside an active channel (`ACTIVE_LINK: BOB_SEC`):
- **Incoming Encrypted Payloads:** Each message card displays its `PAYLOAD_ID`, sender, timestamp, and live `TTL_COUNTDOWN` timer. Contents remain locked until the recipient enters the shared `CIPHER_KEY` and clicks **DECRYPT**.
- **Self-Destruct Controls:** Operatives can immediately destroy a payload from both client state and server storage using **INCINERATE**, or open/download decrypted media payloads.
- **Multi-Modal Cipher Composer:** At the bottom, the sender can type a text payload, record a **Voice Memo**, capture a **Webcam Snapshot**, or attach a **File** (up to 10 MB, with automatic client-side image compression), set a custom `CIPHER_KEY`, and configure the **TTL** slider before clicking **TRANSMIT**.

![Active Encrypted Channel](docs/screenshots/channel.png)

---

## Core Capabilities & Features

- **Client-Side AES-256 Encryption (`src/utils/encryption.ts`):** Uses `crypto-js` (`CryptoJS.AES.encrypt` / `CryptoJS.AES.decrypt`) to encrypt text and Base64-encoded binary payloads locally in the browser, paired with `CryptoJS.SHA256` key hashing for verification.
- **Multi-Modal Encrypted Payloads:**
  - **Text Notes:** Encrypted string payloads.
  - **In-Browser Voice Recorder (`VoiceRecorderUI`):** Captures audio via the browser `MediaRecorder` API and encrypts the resulting audio stream client-side.
  - **Integrated Camera Capture (`CameraModal`):** Captures webcam snapshots directly into memory and encrypts them without writing unencrypted files to disk.
  - **Encrypted File Vault:** Supports images, videos, audio, documents (`.pdf`, `.docx`, `.xlsx`, `.txt`, `.json`, etc.), and archives (`.zip`, `.7z`, `.rar`) up to **10 MB**, with automatic client-side image compression (`compressImageFile` up to 1600×1600 at 0.8 quality).
- **Real-Time Presence & Typing Indicators:** Powered by **Socket.IO**, displaying live online operatives (`presence_update`) and active typing status (`typing` / `stop_typing`).
- **Ephemeral TTL & Burn-on-Read Incineration:** Every payload carries a configurable `expiryTime` (`ttlMinutes`) and can be permanently deleted on demand via `INCINERATE` (`DELETE /api/messages/:id`).

---

## Threat Model & Security Posture

| Threat Vector | Mitigation Implemented |
|---|---|
| **Compromised Server Storage** | `server/data.json` stores only AES-encrypted ciphertext and a SHA-256 hash of the cipher key—never plaintext messages or raw keys. |
| **Credential Theft** | Passwords are salted and hashed with `bcryptjs` (cost factor 10) during `/api/register` and verified with `bcrypt.compare` during `/api/login`. |
| **Forensic Recovery** | Messages auto-expire via TTL (`expiryTime`) and support immediate manual deletion (`INCINERATE`) from the relay store. |
| **Path Traversal / Malicious Filenames** | Filenames are sanitized on both client and server (`sanitizeFileName`), stripping control characters and path separators (`/` and `\`) and capping length at 200 characters. |
| **Payload Abuse / DoS** | Server-side validation enforces strict MIME/type allowlists (`text`, `image`, `video`, `audio`, `file`) and a hard **10 MB** file size ceiling. |

---

## System Architecture

```mermaid
flowchart TD
    subgraph Sender["Sender Device (Browser Sandbox)"]
        RawInput["Plaintext / Voice Memo / Camera / File"]
        Pass["Shared Cipher Key"]
        Compress["Client Image Compression (if image)"]
        AES["CryptoJS AES-256 Encryptor"]
        Hash["SHA-256 Key Hash"]
        Blob["Encrypted Payload + Key Hash + TTL"]

        RawInput --> Compress --> AES
        Pass --> AES
        Pass --> Hash
        AES --> Blob
        Hash --> Blob
    end

    subgraph Relay["Zero-Knowledge Relay Server (Express + Socket.IO :3001)"]
        API["REST API (/api/messages)"]
        WS["Socket.IO Real-Time Hub"]
        Store[("server/data.json (Ciphertext + TTL)")]

        Blob -->|POST /api/messages| API
        API --> Store
        API -->|new_message| WS
    end

    subgraph Recipient["Recipient Device (Browser Sandbox)"]
        Fetch["GET /api/messages/:userId"]
        UserPass["Recipient Enters Shared Cipher Key"]
        ClientDec["CryptoJS AES-256 Decryptor"]
        View["Ephemeral Render / Incinerate"]

        Store -->|Ciphertext Bundle| Fetch
        WS -->|Real-Time Push| View
        Fetch --> ClientDec
        UserPass --> ClientDec
        ClientDec -->|Key Verified| View
    end
```

---

## Application Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Alice as Sender (Alice)
    participant ClientA as Alice's Browser
    participant Server as Express + Socket.IO Relay
    participant ClientB as Bob's Browser
    actor Bob as Recipient (Bob)

    Alice->>ClientA: Composes text, records audio, snaps photo, or attaches file
    Alice->>ClientA: Sets shared Cipher Key + TTL (e.g. 30 min)
    ClientA->>ClientA: Encrypts payload locally (AES-256) & hashes key (SHA-256)
    ClientA->>Server: POST /api/messages { senderId, receiverId, encryptedContent, secretKeyHash, ttlMinutes }
    Server->>Server: Persists encrypted bundle in data.json with expiryTime
    Server-->>ClientB: Socket.IO emits new_message event
    Bob->>ClientB: Opens channel & enters shared Cipher Key
    ClientB->>ClientB: Decrypts ciphertext locally in memory
    ClientB-->>Bob: Displays decrypted text / media preview
    Bob->>ClientB: Clicks INCINERATE (or TTL expires)
    ClientB->>Server: DELETE /api/messages/:id
    Server-->>ClientA: Socket.IO emits message_deleted
```

---

## Tech Stack & Directory Structure

- **Frontend:** React 18, TypeScript, Vite 5 (`@vitejs/plugin-react-swc`, `@vitejs/plugin-basic-ssl`), Tailwind CSS, shadcn/ui (Radix UI), Lucide Icons, React Router v6, `crypto-js`, `socket.io-client`
- **Backend:** Node.js, Express 5, Socket.IO 4, `bcryptjs`, `cors`, JSON file persistence (`server/data.json`)

```text
SDC-Level-3/
├── docs/
│   └── screenshots/          # UI walkthrough screenshots for documentation
│       ├── landing.png
│       ├── register.png
│       ├── login.png
│       ├── dashboard.png
│       └── channel.png
├── server/
│   ├── data.json             # Ephemeral encrypted message & user store
│   └── index.js              # Express REST API & Socket.IO relay server (port 3001)
├── src/
│   ├── components/
│   │   ├── auth/             # LoginForm, RegisterForm
│   │   ├── layout/           # App Layout shell & navigation bar
│   │   ├── message/          # MessageCard, CameraModal, VoiceRecorderUI, InlineError
│   │   └── ui/               # Reusable shadcn/ui primitives
│   ├── context/              # AuthContext & MessageContext (Socket.IO + state)
│   ├── pages/                # LandingPage, LoginPage, RegisterPage, DashboardPage, InboxPage
│   ├── utils/
│   │   └── encryption.ts     # Client-side AES encryption, hashing, & file helpers
│   ├── App.tsx               # Application routing & context providers
│   └── main.tsx              # React DOM entry point
├── .env.example              # Environment variable template
├── package.json              # Scripts & dependencies
├── vite.config.ts            # Vite HTTPS dev server (:8080) & API/WS proxy (:3001)
├── SDC Level-3 Report.docx   # Academic project engineering specification
├── SDC Level-3 Report.pdf    # Full security evaluation & architecture report
└── README.md                 # Project documentation
```

---

## API & Real-Time Event Reference

### REST Endpoints (`server/index.js` — Port `3001`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/register` | Register a new `userId` with a `bcryptjs`-hashed password. |
| `POST` | `/api/login` | Authenticate an existing operative against stored hash. |
| `GET` | `/api/users` | List registered operative IDs. |
| `GET` | `/api/messages/:userId` | Fetch active (non-expired) encrypted messages for `userId`. |
| `POST` | `/api/messages` | Store an encrypted message/file bundle with TTL and broadcast via Socket.IO. |
| `DELETE` | `/api/messages/:id` | Permanently incinerate a message by ID and notify connected clients. |

### Socket.IO Events

- **Client → Server:** `register_socket`, `typing`, `stop_typing`
- **Server → Client:** `presence_update`, `new_message`, `message_deleted`, `user_typing`, `user_stop_typing`

---

## Setup & Local Development

### Prerequisites
- **Node.js** v18.0.0 or higher
- **npm** v9.0.0 or higher

### Installation & Running

```bash
# 1. Clone the repository
git clone https://github.com/StratagemVX/SDC-Level-3.git
cd SDC-Level-3

# 2. Install dependencies
npm install

# 3. Start both the Vite HTTPS frontend (:8080) and Express/Socket.IO backend (:3001)
npm run dev
```

> **Windows PowerShell Note:** If PowerShell execution policy blocks `npm.ps1`, run `npm.cmd install` and `npm.cmd run dev`.

Once running:
- **Frontend:** `https://localhost:8080/` *(Vite uses `@vitejs/plugin-basic-ssl` so `MediaRecorder` and `getUserMedia` camera APIs work over HTTPS; accept the self-signed certificate prompt in your browser.)*
- **Backend Relay:** `http://localhost:3001` *(proxied automatically by Vite for `/api` and `/socket.io`)*

---

## Environment Configuration

Copy `.env.example` to `.env` if you need to customize client configuration:

| Variable | Description | Default |
|---|---|---|
| `VITE_API_URL` | Relay server URL | `http://localhost:3000` |
| `VITE_ENCRYPTION_SALT_ROUNDS` | Key derivation iteration reference | `100000` |

---

## Verification, Build & Production Serve

```bash
# Build production frontend bundle into dist/
npm run build

# Run ESLint code quality checks
npm run lint

# Build frontend and serve both API + static dist/ from Express (:3001)
npm run serve
```

---

## Contributor Attribution

- **Lead Engineer:** Chethan Kumar B S (`StratagemVX`)
- **Institution:** Department of Computer Science & Engineering, MVJ College of Engineering
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
- **Portfolio:** [https://chethan-kumar-portfolio.vercel.app/](https://chethan-kumar-portfolio.vercel.app/)
- **LinkedIn:** [https://linkedin.com/in/chethan-kumar-b-s-781a002bb](https://linkedin.com/in/chethan-kumar-b-s-781a002bb)
