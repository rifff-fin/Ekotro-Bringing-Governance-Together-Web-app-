# Ekotro (একত্র): Bringing Governance Together

![Ekotro cover](frontend/public/cover.jpg)

**Ekotro** is a civic governance platform that connects citizens, ward councillors, mayors, officers,
police and field workers in one place. Citizens report local problems on a map, follow them in real time and
request government services. Officials prioritise, assign and close the work in public.

> **Live demo:** https://ekotro.netlify.app
> **API:** https://ekotrobackend.onrender.com/api
>
> _The backend runs on Render's free tier and sleeps when idle, so the first request can take ~50 seconds._

Built for **CSE471: System Analysis and Design** (Summer 2026, Group 02).

---

## Contents

1. [Features](#features)
2. [Tech stack](#tech-stack)
3. [Architecture](#architecture)
4. [Quick start](#quick-start)
5. [Environment variables](#environment-variables)
6. [API overview](#api-overview)
7. [Deployment](#deployment)
8. [Project structure](#project-structure)
9. [Team](#team)

---

## Features

| Role | What they can do |
|---|---|
| **Citizen** | Report a complaint with photos and a map location, edit or delete it before it is assigned, browse / search / filter public complaints, vote and comment in real time, request services (passport, driving licence, birth certificate…), view and track fines |
| **Councillor / Mayor** | Publish official announcements and progress updates, respond to complaints in their jurisdiction |
| **Officer** | Review the case queue, assign field workers, put cases on hold with a public reason (`HELD_PENDING`), keep a public ledger |
| **Field worker** | Receive assignments, chat with the crew, upload completion reports with before-and-after photos |
| **Police** | Issue digital fines with violation details and evidence; the citizen is notified instantly |
| **Admin** | Dashboard with complaint volume, SLA breaches, hotspots and department activity |

Cross-cutting:

- **Map-first reporting:** Leaflet + OpenStreetMap with MongoDB `2dsphere` geospatial queries
- **Real time:** Socket.IO for comments, activity feeds, notifications and private / crew chat
- **Media:** images stream straight to Cloudinary (compressed, never written to disk), max 8 × 12 MB per complaint
- **Security:** JWT auth, bcrypt password hashing, role-based route protection on both API and UI
- **Priority & SLA:** automatic priority scoring and SLA-breach detection

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, React Router, Axios, Leaflet / React-Leaflet, Socket.IO client, React Icons |
| Backend | Node.js, Express 5, Socket.IO, Multer, JSON Web Tokens, bcryptjs |
| Database | MongoDB Atlas with Mongoose (geospatial indexes) |
| Media | Cloudinary |
| Hosting | Netlify (frontend), Render (backend) |

## Architecture

```mermaid
flowchart LR
    U[Browser<br/>React + Vite] -- REST / JWT --> API[Express API]
    U <-- Socket.IO --> RT[Realtime service]
    API --> DB[(MongoDB Atlas<br/>2dsphere index)]
    API --> CL[Cloudinary<br/>images]
    RT --- API
    subgraph Render
      API
      RT
    end
    subgraph Netlify
      U
    end
```

Request flow for a complaint:

1. The citizen picks a location on the map and attaches photos (`CreateComplaint.jsx`, `MapPicker.jsx`).
2. `POST /api/complaints` passes JWT auth, Multer validates the images, and they are streamed to Cloudinary.
3. The complaint is stored with a GeoJSON point. Priority is scored (`services/priority.js`).
4. Socket.IO pushes the new activity to the feed and notifies the right officials.
5. An officer assigns a field worker, who later uploads a completion report with before-and-after evidence.

## Quick start

**Requirements:** Node.js 20+, a MongoDB connection string (Atlas free tier works) and, for image uploads, a Cloudinary account.

```bash
git clone https://github.com/rifff-fin/Ekotro-Bringing-Governance-Together-Web-app-.git ekotro
cd ekotro

# 1. Backend
npm install
cp .env.example .env        # then fill in MONGODB_URI and JWT_SECRET
npm run seed:officials      # optional: creates mayor / councillor accounts
npm run dev                 # http://localhost:1141

# 2. Frontend (new terminal)
cd frontend
npm install
npm run dev                 # http://localhost:5173
```

The frontend talks to `http://localhost:1141/api` by default. Set `VITE_API_BASE_URL` and
`VITE_SOCKET_URL` to point it somewhere else.

## Environment variables

Backend (`.env` in the repository root, see [`.env.example`](.env.example)):

| Variable | Required | Description |
|---|---|---|
| `MONGODB_URI` | yes | MongoDB connection string |
| `JWT_SECRET` | yes | Secret used to sign login tokens |
| `MONGODB_DB_NAME` | no | Database name (default `ekotro`) |
| `CLIENT_ORIGIN` | no | Allowed CORS origin, e.g. `https://ekotro.netlify.app` (default: any) |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | for uploads | Image hosting; uploads are refused safely when missing |
| `PORT` | no | API port (default `1141`) |
| `SLA_THRESHOLD_HOURS` | no | Hours before a complaint counts as an SLA breach (default `24`) |
| `HEATMAP_PRIORITY_THRESHOLD` | no | Minimum priority shown on the hotspot map (default `60`) |
| `OFFICIAL_SEED_PASSWORD` | no | Password for accounts created by `seed:officials` |
| `MONGODB_DNS_SERVERS` | no | Custom DNS servers if your network blocks SRV lookups |

Frontend (`frontend/.env` or build settings):

| Variable | Description |
|---|---|
| `VITE_API_BASE_URL` | API base URL, e.g. `https://ekotrobackend.onrender.com/api` |
| `VITE_SOCKET_URL` | Socket.IO server URL, e.g. `https://ekotrobackend.onrender.com` |

## API overview

| Base path | Purpose |
|---|---|
| `/api/auth` | Register, login, current user |
| `/api/complaints` | Create, list, filter (incl. geospatial), update, delete, vote, comment, assign |
| `/api/announcements` | Official announcements and progress updates |
| `/api/fines` | Issue, list and dispute digital fines |
| `/api/notifications` | User notifications |
| `/api/completion-reports` | Field-worker completion reports with before-and-after images |
| `/api/service-requests` | Government service requests |
| `/api/officers` | Officer role management and assignment |

## Deployment

- **Frontend → Netlify.** [`netlify.toml`](netlify.toml) builds `frontend/` and serves `frontend/dist`
  with an SPA redirect. The API URLs are set as build environment variables there.
- **Backend → Render.** A Node web service with build `npm install`, start `npm start`, and the
  environment variables above. Set `CLIENT_ORIGIN` to the Netlify URL.

## Project structure

```text
├── server.js              Express + Socket.IO entry point
├── config/db.js           MongoDB connection
├── controllers/           Route handlers (complaints, fines, auth, officers…)
├── middleware/            JWT auth, role checks, upload limits
├── models/                Mongoose schemas (Complaint has a 2dsphere index)
├── routes/                REST routes mounted under /api
├── services/              Cloudinary, priority scoring, realtime events
├── scripts/               Seed scripts
└── frontend/
    └── src/
        ├── pages/         Feed, map, dashboards, fines, services…
        ├── components/    Cards, map picker, chat, notifications
        ├── context/       Auth context
        └── services/api.js Axios client with JWT header
```

## Team

| Member | Main contributions |
|---|---|
| **Abdullah Al Rifat** | Complaint submission, Socket.IO real-time comments, official announcements, officer roles, Cloudinary optimisation, admin dashboard, overall integration and deployment |
| **Ariful Islam Naeem** | Shared auth and React foundation, complaint edit / delete before assignment, Leaflet + MongoDB geospatial mapping, field-worker completion reports with before-and-after images, police digital fines with citizen notifications |
| **Samara Shahjeen Huq** | Public complaint search and filters, comments and replies, government service portal, fine review and disputes |
| **S M Sabbir Haque Emon** | Cloudinary image hosting, complaint voting, internal crew coordination chat, `HELD_PENDING` state with public ledger |

The full project report is in [`PROJECT_REPORT_EKOTRO.md`](PROJECT_REPORT_EKOTRO.md) and [`Project Report.pdf`](Project%20Report.pdf).
