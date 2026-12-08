<p align="center">
  <img src="assets/betbot-logo.png" alt="BETBOT logo" width="140" />
</p>

<h1 align="center">BETBOT</h1>

<p align="center">
  A full-stack NBA analytics platform that builds data-driven Same Game Multis at a target price.<br/>
  <a href="https://www.betbot.au"><b>Live at betbot.au</b></a>
</p>

<p align="center">
  <code>Python</code> · <code>FastAPI</code> · <code>React</code> · <code>TypeScript</code> · <code>Supabase</code> · <code>PostgreSQL</code> · <code>Docker</code> · <code>Vercel</code> · <code>Render</code>
</p>

---

BETBOT is a live product my two teammates and I built and run. Users pick an NBA game, a bookmaker, a number of legs and a target multiplier (say 5.0x), and BETBOT searches thousands of player-prop combinations to find the multi with the best estimated win probability at that price. People sign up, sign in and share slips, it's deployed on cloud infrastructure, and a job refreshes NBA player stats every night.

> The production source lives in a private repo, since BETBOT is a live product with a three-person team behind it. This page covers the architecture and, in detail, the part I owned: the API, the frontend-backend integration, deployment and the database. I'm happy to walk through the code in an interview.

## What it does

- **Target-odds parlay builder** - finds the player-prop combination with the best win probability at the price the user asks for
- **Statistical model** - blends empirical hit rates (with Bayesian smoothing), a normal-distribution model of player output, and the bookmaker's implied probability
- **Same Game Multi pricing** - models how correlation between legs changes the SGM price, and applies a separate, conservative penalty to the probability
- **Accounts** - Supabase auth with email verification, magic links, password reset and profiles
- **BetBucks credits** - a race-safe daily credit system in Postgres with role-based limits and a scheduled reset
- **Shareable slips** - any generated multi can be shared with a public link
- **Nightly data pipeline** - a GitHub Actions job checks whether games were played and updates player stats incrementally

## Architecture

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

## My part: deployment, integration and backend

BETBOT was a three-person project: one teammate built the probability engine and the stats pipeline, another designed the frontend, and I took the project from working code to a deployed product - the deployment and infrastructure, the frontend-backend integration, and a share of the FastAPI backend.

**Deployment and infrastructure (my main area).** I merged the separate frontend and backend repos into a single monorepo, containerised the backend with Docker, and wrote the Render blueprint - a pinned Python 3.11 runtime, build and start commands, a health-check endpoint and environment variables. I deployed the frontend to Vercel with SPA rewrites so client-side routes like shared slips resolve, set up the production CORS allowlist in place of a wildcard, and moved the API keys and secrets out of the code into environment variables on Render and Vercel. Most of the work that turned a repo that ran locally into a live site at betbot.au was mine.

**Frontend-backend integration and UX.** This is where the frontend (designed by a teammate) met real data, and most of it was mine. I reworked game selection so games are ordered upcoming → live → finished and grouped by actual calendar day, handled the empty state when a slate has no available games, and gated live, finished and next-day games. I fixed shareable slip links end to end, and persisted the active slip across navigation so a generated multi is never lost when the user moves between pages. I also handled the display-name flow and forced a re-login after a password reset.

**Backend (FastAPI).** I worked on the FastAPI backend alongside my teammate, with substantial work across `server.py`, `auth.py` and the config. My clearest contributions were the game-gating logic (blocking live and finished games, gating tomorrow's), the auth-related endpoints, and hardening the backend for deployment - the Dockerfile, the Render runtime and requirements, the health endpoint and the CORS configuration.

**Database and auth (Supabase).** The database and auth run on Supabase, and I managed most of it directly in the Supabase console rather than through migrations in the repo - the PostgreSQL tables, the authentication settings, and users and roles. On the app side I wired Supabase Auth into the frontend and backend (the auth context, the Supabase client and the auth endpoints).

**Branding, SEO and analytics.** I did the dark-mode styling across the app and the branded HTML emails (verification, magic link and password reset), the favicons, logos and PWA icons, and the SEO and social metadata in the page head, and I integrated PostHog and Vercel Web Analytics for production monitoring.

### What I worked on, at a glance

- **Deployment:** monorepo setup, Dockerfile, Render blueprint (`render.yaml`, Python 3.11, health check), Vercel config (`vercel.json`), production CORS, environment-based secrets
- **Backend:** FastAPI server (`server.py`), auth (`auth.py`), config, game-gating logic, deployment hardening
- **Frontend pages:** the slip generator (`AutoSlip`), game selection (`GameSelect`), the profile page, and the sign-in and password-reset screens, plus the app shell and routing (`App.tsx`, `main.tsx`)
- **Integration:** wiring the UI to live NBA odds, persisting the active slip across navigation, end-to-end shareable slip links
- **Database & auth:** managed the Supabase/PostgreSQL project in the console (tables, auth settings, users and roles); Supabase Auth flows, display-name handling, forced re-login after a password reset
- **Branding & SEO:** dark mode, branded transactional emails, favicons and PWA icons, page metadata (`index.html`)
- **Analytics:** PostHog and Vercel Web Analytics

Here's the request flow the app follows, end to end:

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

## Tech stack

**Frontend** - React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router, React Hook Form
**Backend** - Python, FastAPI, Uvicorn, Pydantic, NumPy, SciPy, pandas
**Data & auth** - Supabase (PostgreSQL, Auth), SQL migrations
**Infra** - Docker, Render, Vercel, GitHub Actions
**Integrations** - The Odds API, NBA stats API, Resend, PostHog

The most useful thing I took from this project was everything that only shows up once a project leaves localhost - getting the API contract right between a TypeScript frontend and a Python backend, and working through the CORS, runtime, port, health-check and environment issues that come with running across two hosting platforms, on a codebase shared with someone else.

---

<p align="center"><sub>BETBOT is an analytics tool for entertainment. Please gamble responsibly.</sub></p>
