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

## My part: API, integration and deployment

BETBOT was a three-person project: one teammate built the probability engine and the stats pipeline, another designed the frontend, and I owned the middle and the plumbing - the API that connects the frontend to the Python engine, the production deployment, and the Supabase/PostgreSQL database.

**The REST API (FastAPI).** I wrote the first FastAPI server, which turned what had been a command-line tool into a web service. The main endpoints are `GET /api/games` (live games and bookmakers from The Odds API) and `POST /api/slip/generate`, which validates the request with Pydantic and returns an optimised multi. I added the business rules that live at the API boundary too - a time-window check that blocks slips for games already in progress, and an authenticated account-deletion endpoint protected by a JWT dependency that removes the user through the Supabase Admin API.

**Frontend ↔ backend.** I wrote the typed API client (`lib/api.ts`) that the React app talks to, with an environment-driven base URL so the same build runs locally and in production. I wired the backend into the UI so game selection and slip generation use real NBA odds instead of mock data, and made sure state stayed consistent - the active slip survives navigation, shared slip links work end to end, and the profile and password-reset flows are hooked into Supabase Auth.

**Deployment.** I merged the separate frontend and backend repos into one, containerised the backend with Docker and wrote the Render blueprint (pinned Python runtime, build and start commands, environment variables), and deployed the frontend to Vercel with SPA rewrites so client-side routes like shared slips resolve. I tightened CORS from a wildcard down to an explicit allowlist of our domains, and moved every secret out of the code into environment variables on Render and Vercel. Vercel Web Analytics and PostHog went in for production monitoring.

**Database.** I managed the Supabase/PostgreSQL database - applying schema migrations, managing users, roles and admin accounts, and maintaining the tables behind auth, profiles and the credit system - and integrated Supabase Auth with the backend.

Here's the request flow I built, end to end:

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
