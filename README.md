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

> **Note:** The production source code is in a private repository because BETBOT is a live product maintained by a two-person team. This repo documents the architecture, the engineering problems, and my contributions. I'm happy to walk through the code in an interview.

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

## 👨‍💻 My Contributions

I'm one of the two developers and made ~90 commits. My focus was **infrastructure, deployment, authentication and front-end product experience**:

- **Monorepo & deployment:** set up the backend + frontend monorepo, containerised the FastAPI backend with **Docker** and deployed it to **Render**, deployed the frontend to **Vercel**, and configured CORS and environment-based secrets
- **Authentication flows:** password reset (with forced re-login), display-name handling and the profile page, integrated with Supabase Auth
- **Slip sharing:** built and debugged public shareable slip URLs end-to-end
- **Core UX:** reworked game selection (upcoming → live → finished ordering, handling slates with no available games) and persisted the active slip across navigation so users don't lose a generated multi
- **Design & branding:** dark mode, branded HTML email templates (verification, magic link, password reset), favicons and SEO/social metadata
- **Product analytics:** integrated PostHog and Vercel Web Analytics to understand user behaviour

## 🛠️ Tech Stack

**Frontend:** React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router, React Hook Form<br/>
**Backend:** Python, FastAPI, Uvicorn, Pydantic, NumPy, SciPy, pandas<br/>
**Data & Auth:** Supabase (PostgreSQL, Auth), SQL migrations<br/>
**Infra & DevOps:** Docker, Render, Vercel, GitHub Actions (scheduled jobs)<br/>
**Integrations:** The Odds API, NBA stats API, Resend (email), PostHog (analytics)

## 📚 What I learned

- Taking a project from localhost to a **production deployment** with separate frontend and backend hosts, and debugging the CORS, runtime and environment problems along the way
- Designing auth and credit systems that hold up under real users, including race-safe credit updates and secure password-reset flows
- Keeping a dataset fresh automatically with **scheduled CI jobs** instead of manual updates
- Working in a two-person team with shared ownership of a live codebase

---

<p align="center"><i>BETBOT is an analytics tool for entertainment purposes. Please gamble responsibly.</i></p>
