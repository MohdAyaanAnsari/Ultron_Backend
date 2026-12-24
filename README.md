# Ultron — Backend

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socket.io&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logo=groq&logoColor=white)

</div>

**Real-time AI chat backend powered by Groq (qwen/qwen3.8-27b) with FAQ-grounded responses, PostgreSQL persistence, and Socket.IO messaging.**

- **Live App:** `https://ultron.appwrite.network`
- **Live API:** `https://ultron-backend-qoe2.onrender.com`
- **Frontend Repo:** `https://github.com/MohdAyaanAnsari/Ultron_Frontend`
- **Backend Repo:** `https://github.com/MohdAyaanAnsari/Ultron_Backend`


---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
- [Socket Events](#socket-events)
- [Architecture](#architecture)
- [Screenshots](#screenshots)
- [Deployment](#deployment)
- [Contributing](#contributing)

---

## Overview

Real-time AI chat server built with Express and Socket.IO using Groq's qwen/qwen3.8-27b model grounded in a PostgreSQL FAQ knowledge base, with per-session persistence and a midnight IST cleanup cron.

---

## Features

- **Real-time messaging:** Socket.IO WebSocket transport.
- **AI responses:** Groq `llama-3.1-8b-instant`.
- **FAQ grounding:** Structured PostgreSQL knowledge base as primary source of truth.
- **Session persistence:** Chats and messages stored in PostgreSQL.
- **FAQ caching:** In-memory cache with 1-hour TTL.
- **Multi-turn context:** Last 10 messages passed per turn.
- **Daily cleanup cron:** Purges chats/messages every midnight (IST).
- **Category suggestions:** Topic-based FAQ prompts.
- **Keepalive pings:** Self-ping every 5 minutes in production to reduce cold starts.
- **CORS guard:** Origin-restricted via environment config.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Runtime | Node.js |
| Language | TypeScript |
| Framework | Express.js v5 |
| Real-time | Socket.IO v4 |
| Database | PostgreSQL (`pg` Pool) |
| AI Provider | Groq API |
| Model | `qwen/qwen3.8-27b` |
| Scheduler | `node-cron` |
| Dev Server | `ts-node-dev` |

---

## Project Structure

```text
Ultron_Backend/
├── src/
│   ├── server.ts                 # Express + Socket.IO entry point
│   ├── config/
│   │   └── db.ts                 # PostgreSQL connection pool
│   ├── routes/
│   │   └── categories.routes.ts  # GET /api/faqs/categories
│   └── sockets/
│       └── socket.ts             # Socket.IO handlers + AI logic
├── package.json
├── tsconfig.json
└── .gitignore
```

---

## Getting Started

### Prerequisites

- Node.js v18+
- PostgreSQL (local or hosted)
- Groq API key (`console.groq.com`)

### Installation

```bash
git clone https://github.com/MohdAyaanAnsari/YOUR_BACKEND_REPO_HERE.git
cd YOUR_BACKEND_REPO_HERE
npm install
```

### Environment Variables

Create `.env` in the project root (never commit):

```env
PORT=5000
NODE_ENV=development
DATABASE_URL=postgresql://user:password@localhost:5432/ultron_db
GROQ_API_KEY=your_groq_api_key_here
FRONTEND_URL=http://localhost:3000
SERVER_URL=https://your-deployed-backend-url.com
```

### Database Setup

```sql
CREATE TABLE faq (
  id        SERIAL PRIMARY KEY,
  question  TEXT NOT NULL,
  answer    TEXT NOT NULL,
  category  VARCHAR(100)
);

CREATE TABLE chats (
  id         UUID PRIMARY KEY,
  title      VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE messages (
  id         SERIAL PRIMARY KEY,
  chat_id    UUID REFERENCES chats(id) ON DELETE CASCADE,
  question   TEXT NOT NULL,
  answer     TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Running the Server

```bash
npm run dev     # Hot reload
npm run build   # Compile TypeScript
npm start       # Production server
```

Default port: `http://localhost:5000`.

---

## API Reference

### `GET /`

Health check (`Server Running`).

### `GET /api/faqs/categories`

Returns distinct FAQ categories:

```json
{
  "success": true,
  "data": ["get_started", "about_me", "about_my_creator"]
}
```

Error:

```json
{
  "success": false,
  "error": "Failed to fetch categories"
}
```

---

## Socket Events

### Client -> Server

| Event | Payload | Description |
| :--- | :--- | :--- |
| `send_message` | `{ msg: string, chatId?: string }` | Send prompt; creates a session if `chatId` is omitted. |
| `get_suggestions` | `{ category: string }` | Fetch FAQ questions for a category. |

### Server -> Client

| Event | Payload | Description |
| :--- | :--- | :--- |
| `receive_message` | `{ chatId, question, answer }` | Model response. |
| `suggestions` | `{ questions: string[] }` | Matching FAQ prompts. |

---

## Architecture

```text
Client (Socket.IO)
       │
       ▼
  socket.ts
       ├── get_suggestions ──▶ DB ──▶ emit "suggestions"
       └── send_message
               ├── Load FAQ cache (1h TTL)
               ├── Load last 10 messages
               ├── Groq API (llama-3.1-8b-instant)
               ├── Persist chat/message (transaction)
               └── emit "receive_message"
```

System prompt rules: ground answers in FAQ first, paraphrase naturally, fall back to general knowledge if unmatched, keep tone conversational.

---

## Screenshots

- Socket/DB flow or logs: 
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6cf49e6d-a9b7-4254-90c9-5558cd48c0f4" />

---

## Deployment

Targets Render, Railway, or Fly.io. Set `NODE_ENV=production`, configure `SERVER_URL` for keepalive pings, and keep SSL enabled on PostgreSQL (`rejectUnauthorized: false`).

```bash
npm run build && npm start
```

---

## Contributing

1. Fork the repo
2. Branch: `git checkout -b feat/your-feature`
3. Commit and push
4. Open a PR
