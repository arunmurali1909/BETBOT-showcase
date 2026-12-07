<p align="center">
  <img src="assets/betbot-logo.png" alt="BETBOT logo" width="160" />
</p>

<h1 align="center">BETBOT</h1>

<p align="center">
  <b>A full-stack NBA analytics platform that builds data-driven Same Game Multis at a target price.</b><br/>
  <a href="https://www.betbot.au"><b>🌐 Live at betbot.au</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white" />
  <img src="https://img.shields.io/badge/Render-46E3B7?logo=render&logoColor=black" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white" />
</p>

> **Note:** The production source code is in a private repository because BETBOT is a live product maintained by a two-person team. This repo documents the architecture and **my part of it: the API layer, frontend–backend integration, deployment and database**. I'm happy to walk through the code in an interview.

---

## 📌 Overview

Users choose an NBA game, a bookmaker, the number of legs and a **target multiplier** (e.g. 5.0x). BETBOT then searches thousands of player-prop combinations and returns the multi with the **highest estimated win probability** at that price.

It is a real production system: users sign up, sign in and share slips, it is deployed on cloud infrastructure, and an automated pipeline refreshes NBA player statistics every night.

## ✨ Key Features

| Feature | Description |
|---|---|
| 🎯 **Target-odds parlay builder** | Finds the combination of player props with the best win probability at the user's chosen price |
| 📊 **Statistical probability model** | Blends empirical hit rates (with Bayesian smoothing), a normal-distribution model of player output, and bookmaker-implied probability |
| 🔗 **Same Game Multi correlation modelling** | Models how correlated legs affect SGM pricing, and applies a separate conservative penalty to probability |
| ⚡ **Search with early stopping** | Smart combinatorial search that scores candidates and stops early when further search is unlikely to improve the result |
| 🔐 **Accounts & auth** | Supabase auth with email verification, magic links, password reset and profile management |
| 🪙 **BetBucks credit system** | Race-safe daily credits stored in Postgres, with role-based limits and a scheduled daily reset |
| 🔗 **Shareable slips** | Generated multis can be shared with a public link |
| 🌙 **Polished UX** | Responsive React UI with dark mode, live/upcoming game states and branded transactional emails |
| 🤖 **Automated data pipeline** | A nightly GitHub Actions job checks whether games were played and incrementally updates player stats |

## 🏗️ Architecture

```mermaid
flowchart LR
    U[User] --> FE["React + TypeScript SPA<br/>(Vite, Tailwind, shadcn/ui)<br/>Hosted on Vercel"]
    FE -->|REST / JSON| BE["FastAPI backend<br/>Docker on Render"]
    FE -->|Auth| SB[(Supabase<br/>Auth + PostgreSQL)]
    BE --> SB
    BE --> ODDS[The Odds API<br/>AU bookmaker odds]
    BE --> STATS[(Player stats store)]
    GA["GitHub Actions<br/>nightly cron"] -->|NBA stats update| STATS
    BE --> MAIL[Resend<br/>transactional email]
    FE --> AN[PostHog + Vercel<br/>analytics]
```

## 🧠 How the parlay engine works

1. **Ingest:** pull live player-prop markets for the selected game from The Odds API, filtered to Australian bookmakers.
2. **Estimate:** compute each leg's probability of success from season averages, recent form (last N games) and historical hit rates, then blend them with the bookmaker's implied probability.
3. **Price:** model how correlation between legs affects the bookmaker's SGM price. This is kept separate from step 4 so pricing and risk are never confused.
4. **Search:** score candidate combinations near the target odds, rank them by conservative joint probability, and stop early once the search stops improving.
5. **Return:** send the best slip with its legs, estimated probability, SGM odds and potential payout.

## 👨‍💻 My Role: API, Integration & Deployment

BETBOT was built by a two-person team. My teammate led the probability engine and the stats data pipeline. **I owned the middle of the stack:** the API layer that connects the React frontend to the Python engine, the production deployment on Vercel and Render, and the Supabase PostgreSQL database.

### 🔌 REST API layer (FastAPI)
- **Built the first FastAPI server** that exposed the Python parlay engine over HTTP, turning a command-line tool into a web service:
  - `GET /api/health`: service health check
  - `GET /api/games`: live NBA games and bookmakers from The Odds API
  - `POST /api/slip/generate`: validated slip requests (Pydantic models) for game, bookmaker, legs, target multiplier and stake → optimised multi
- **Added business rules at the API boundary:** a time-window check (`is_game_live`) that blocks slips for games already in progress, and gating for live, finished and next-day games
- **Built an authenticated `POST /api/account/delete` endpoint** protected by a JWT dependency (`Depends(get_current_user)`) that removes the user through the **Supabase Admin API**, with error handling and logging
- Added a separate `/health` endpoint for Render's platform health checks

### 🔗 Frontend ↔ backend integration
- **Wrote the typed API client** (`lib/api.ts`) that connects the React/TypeScript UI to the backend, using an environment-driven base URL (`VITE_API_BASE_URL`) so the same build works locally and in production
- **Wired the backend into the UI:** game selection, bookmaker selection and the slip-generation flow now use real NBA odds and player props in place of mock data
- **Kept state consistent across the integration:** the active slip persists across navigation, shareable slip URLs work end-to-end, and the profile, display name and password-reset flows are wired into Supabase Auth

### ☁️ Deployment & DevOps
- **Merged the separate frontend and backend repos into one monorepo** (backend + frontend, 120+ files) to simplify development and deployment
- **Containerised the backend with Docker** (`python:3.11-slim`, Uvicorn) and wrote the **Render Blueprint** (`render.yaml`) with the build/start commands, a pinned Python 3.11 runtime and environment variables
- **Deployed the frontend on Vercel** with SPA rewrites (`vercel.json`) so client-side routes like shared slip links resolve correctly
- **Configured CORS for production**, replacing the wildcard `allow_origins=["*"]` with an explicit allowlist of the Vercel and Render domains
- **Moved secrets out of the code:** API keys and Supabase credentials are injected through Render and Vercel environment variables instead of being committed
- Added Vercel Web Analytics and PostHog for production monitoring

### 🗄️ Database (Supabase / PostgreSQL)
- Managed the production **Supabase PostgreSQL** database: applied SQL schema migrations, managed users, roles and admin accounts, and maintained the tables behind auth, profiles and the BetBucks credit system
- Integrated Supabase Auth with the backend, from JWT-protected endpoints to admin-level user operations

### 🔄 Request flow I built

```mermaid
sequenceDiagram
    participant UI as React UI (Vercel)
    participant API as FastAPI (Render, Docker)
    participant DB as Supabase (Auth + Postgres)
    participant Odds as The Odds API
    participant Engine as Parlay engine

    UI->>DB: Sign in → JWT
    UI->>API: POST /api/slip/generate (JWT, game, legs, target odds)
    API->>DB: Verify user, check credits
    API->>Odds: Fetch game + player props
    API->>API: Reject if game is live
    API->>Engine: Find best multi at target odds
    Engine-->>API: Legs, win probability, SGM odds
    API-->>UI: JSON slip → rendered + shareable link
```

## 🛠️ Tech Stack

**Frontend:** React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router, React Hook Form<br/>
**Backend:** Python, FastAPI, Uvicorn, Pydantic, NumPy, SciPy, pandas<br/>
**Data & Auth:** Supabase (PostgreSQL, Auth), SQL migrations<br/>
**Infra & DevOps:** Docker, Render, Vercel, GitHub Actions (scheduled jobs)<br/>
**Integrations:** The Odds API, NBA stats API, Resend (email), PostHog (analytics)

## 📚 What I learned

- **Designing an API contract** between a TypeScript frontend and a Python backend, and keeping both sides in sync as features changed
- **Taking a project from localhost to production** across two hosting platforms, and debugging the problems that only appear once deployed: CORS, runtime versions, ports, health checks and environment variables
- **Handling secrets and security properly:** environment-based configuration, locked-down CORS and JWT-protected endpoints
- **Working on a shared live codebase** in a two-person team, with clear ownership of the integration and infrastructure layers

---

<p align="center"><i>BETBOT is an analytics tool for entertainment purposes. Please gamble responsibly.</i></p>
