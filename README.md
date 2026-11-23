# 📝 NoteStack — Enterprise Note Taking API with Distributed Rate Limiting

<div align="center">

![NoteStack Banner](https://img.shields.io/badge/NoteStack-MERN_with_Upstash_Rate_Limiting-00E9A3?style=for-the-badge&logo=redis&logoColor=black)

**A high-reliability full-stack note-taking platform and hardened REST API featuring distributed Upstash Redis sliding-window rate limiting and type-safe React UI.**

[![React](https://img.shields.io/badge/React-TypeScript-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-REST_API-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-Backend_Engine-black?style=flat-square)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_ODM-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Upstash Redis](https://img.shields.io/badge/Upstash-Serverless_Redis-00E9A3?style=flat-square&logo=redis&logoColor=black)](https://upstash.com/)
[![Rate Limiting](https://img.shields.io/badge/Security-Sliding_Window_Rate_Limiter-red?style=flat-square)](https://upstash.com/docs/redis/features/ratelimiting)

</div>

---

## 📖 Overview

**NoteStack** is a full-stack note workspace and API built to showcase defensive backend engineering practices. Beyond providing an intuitive, distraction-free environment for authoring, editing, and managing persistent notes, the core architectural focus is **API survivability and DDoS mitigation**.

Utilizing **Upstash Serverless Redis** and the `@upstash/ratelimit` algorithm, NoteStack enforces a globally distributed **sliding-window rate limiter** that monitors incoming client traffic by IP address. When rate caps are exceeded, the API gracefully rejects excess traffic with `HTTP 429 Too Many Requests` while the frontend dynamically presents a real-time countdown timer to inform users when access will resume.

---

## 🏗️ Rate-Limiting Architecture

```mermaid
sequenceDiagram
    autonumber
    actor Client as React Client (TypeScript)
    participant MW as Express rateLimiter Middleware
    participant Redis as Upstash Serverless Redis
    participant Controller as notesController
    participant DB as MongoDB Atlas

    Client->>MW: HTTP Request (GET / POST / PUT / DELETE)
    MW->>Redis: ratelimit.limit(client_ip)
    
    alt Request within Quota (success = true)
        Redis-->>MW: { success: true, remaining: 9, reset: timestamp }
        MW->>Controller: next()
        Controller->>DB: Execute Note Query / Mutation
        DB-->>Controller: Return Document
        Controller-->>Client: HTTP 200 / 201 + Note Payload
    else Quota Exceeded (success = false)
        Redis-->>MW: { success: false, remaining: 0, reset: timestamp }
        MW-->>Client: HTTP 429 Too Many Requests (Retry-After header)
        Client->>Client: Render RateLimitedUI with countdown timer
    end
```

- **Sliding-Window Counter Algorithm**: Unlike naive fixed-window counters that allow traffic bursts at window boundaries, the sliding-window algorithm provides continuous mathematical rate smoothing.
- **Serverless Redis State**: Rate-limiting state is decoupled from Express server memory and stored in Upstash Redis, enabling the backend to scale across multiple serverless instances or PM2 cluster processes without desynchronizing client quotas.
- **Graceful Client Degradation**: The frontend catches 429 responses via Axios interceptors, activating `RateLimitedUI.tsx` with a live visual progress indicator until the reset window expires.

---

## ✨ Key Features

- 🛡️ **Distributed DoS / Brute-Force Protection**: IP-level request gating powered by `@upstash/ratelimit`.
- ⚡ **Optimistic Custom Hooks**: Data fetching and mutation hooks (`useNotes`, `useCreateNotes`, `useDeleteNotes`, `useUpdateNotes`) with instant UI feedback.
- 📋 **CRUD Note Lifecycle**: Rich note authoring supporting long-form descriptions, title indexing, and timestamp ordering.
- 🎨 **Minimalist Responsive UI**: Built with modern CSS variables, responsive note grid layouts, and clean typography.
- 🚨 **Defensive Error Handling**: Automated fallback states (`NotesNotFound.tsx`) and graceful database disconnect recovery.

---

## 📂 Project Structure

```text
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── db.js                 # MongoDB connection logic
│   │   │   └── upstash.js            # Upstash Redis & Ratelimit instance
│   │   ├── controllers/
│   │   │   └── notesController.js    # Note CRUD business handlers
│   │   ├── middleware/
│   │   │   └── rateLimiter.js        # Sliding-window rate limiter middleware
│   │   ├── models/
│   │   │   └── Note.js               # Mongoose schema for notes
│   │   ├── routes/
│   │   │   └── notesRoutes.js        # API endpoints binding
│   │   └── server.js                 # Express server bootstrap
│   └── package.json
└── frontend/
    ├── src/
    │   ├── api/
    │   │   ├── apiClient.ts          # Axios client with base URL & interceptors
    │   │   └── noteApi.ts            # Note REST endpoints
    │   ├── components/
    │   │   ├── Navbar.tsx            # Global navigation & create action
    │   │   ├── NoteCard.tsx          # Card preview with delete/edit triggers
    │   │   ├── NotesNotFound.tsx     # Empty state placeholder
    │   │   └── RateLimitedUI.tsx     # 429 Warning banner with live countdown
    │   ├── hooks/
    │   │   ├── useNotes.ts           # Fetch & cache note list
    │   │   ├── useCreateNotes.ts     # Create mutation
    │   │   ├── useUpdateNotes.ts     # Update mutation
    │   │   └── useDeleteNotes.ts     # Delete mutation
    │   ├── pages/
    │   │   ├── HomePage.tsx          # Main note grid
    │   │   ├── CreatePage.tsx        # Authoring interface
    │   │   └── NoteDetailPage.tsx    # Single note inspect & edit
    │   └── types/
    │       └── note.ts               # TypeScript data interfaces
    ├── tailwind.config.js
    └── package.json
```

---

## 🚦 Getting Started

### Prerequisites
- Node.js 18+
- MongoDB URI
- Upstash Redis account (`UPSTASH_REDIS_REST_URL` & `UPSTASH_REDIS_REST_TOKEN`)

### Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Khanhbroo/mern_notetakingapp.git
   cd mern_notetakingapp
   ```

2. **Configure Backend:**
   ```bash
   cd backend
   npm install
   ```
   Create a `.env` file in `backend/`:
   ```env
   PORT=5001
   MONGO_URI=your_mongodb_connection_string
   UPSTASH_REDIS_REST_URL=your_upstash_redis_rest_url
   UPSTASH_REDIS_REST_TOKEN=your_upstash_redis_rest_token
   CLIENT_URL=http://localhost:5173
   ```

3. **Configure Frontend:**
   ```bash
   cd ../frontend
   npm install
   ```
   Create a `.env` file in `frontend/`:
   ```env
   VITE_API_BASE_URL=http://localhost:5001/api/notes
   ```

4. **Run Locally:**
   - Backend: `cd backend && npm run dev`
   - Frontend: `cd frontend && npm run dev`
   - Visit [http://localhost:5173](http://localhost:5173).

---

## 👨‍💻 Author

**Nguyen Quoc Khanh (KhanhBro)**  
- GitHub: [@Khanhbroo](https://github.com/Khanhbroo)  
- Email: [khanhmathias532211@gmail.com](mailto:khanhmathias532211@gmail.com)
