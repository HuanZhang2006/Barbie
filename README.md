<div align="center">

# 💸 Barbie Cloud

**Master your finances.**

Track income, expenses, budgets and subscriptions in one place, convert between currencies,
and log spending by simply messaging a Telegram bot.

[![Live](https://img.shields.io/badge/live-barbie.nalanda.online-2563eb?style=for-the-badge)](https://barbie.nalanda.online)
[![Preview](https://img.shields.io/badge/preview-%2Fpreview-7c3aed?style=for-the-badge)](https://barbie.nalanda.online/preview/)

![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite 7](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%209-47A248?logo=mongodb&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-bot-26A5E4?logo=telegram&logoColor=white)
![Deploy](https://github.com/HuanZhang2006/Barbie/actions/workflows/deploy.yml/badge.svg)

**English** · [简体中文](README.zh-CN.md)

<img src="docs/images/landing.jpg" width="760" alt="Barbie Cloud landing page" />

</div>

---

## ✨ Features

| | Module | What it does |
| --- | --- | --- |
| 🔁 | **Subscriptions** | Track Netflix, Spotify & co. Renewal dates are calculated for you. |
| 🧾 | **Expenses** | Log daily spending and break it down by month and category. |
| 🎯 | **Budgets** | Set monthly limits and watch progress in real time, with alerts. |
| 💼 | **Income** | Manage multiple income sources and see summaries. |
| 💱 | **Currency** | Live exchange rates and your own saved currency pairs. |
| 📊 | **Analytics** | A dashboard with charts for your whole financial picture. |
| 🤖 | **Telegram bot** | Connect your own bot, send `/add` plus a text or a receipt photo, and AI turns it into an expense or subscription. It can create, update or delete records. |
| 🛡️ | **Admin** | A separate admin login and dashboard for site-wide statistics. |

## 🏗️ Architecture

```mermaid
flowchart LR
    U[🧑 Browser] -->|HTTPS| NG[Nginx<br/>barbie.nalanda.online]
    NG -->|/| FE[React SPA<br/>static build]
    NG -->|/api| BE[Express API<br/>pm2 · :4273]
    NG -->|/preview| PFE[Preview SPA]
    NG -->|/preview/api| PBE[Preview API<br/>pm2 · :4274]
    BE --> DB[(MongoDB Atlas)]
    BE --> RD[(Upstash Redis)]
    BE --> AJ[Arcjet<br/>rate limit · bot · shield]
    TG[📱 Telegram] <--> BE
    BE -->|parse text / receipts| AI[LLM gateway]
    BE -->|password reset| MAIL[SMTP]
```

<details>
<summary><b>Modular backend</b>: every module has the same layers</summary>

```text
apps/backend/src/modules/
├── auth/          sign-up, login, password reset
├── user/          profiles
├── subscription/  subscriptions & renewals
├── expenses/      expense tracking
├── budgets/       budgets & alerts
├── income/        income sources
├── currency/      exchange-rate service
├── convertPair/   saved currency pairs
├── analytics/     dashboard data
├── telegramBot/   per-user bots, AI record parsing
└── admin/         admin auth & dashboard
```

Controller → Service → Repository → Model, with Joi validation at the edge.
</details>

<details>
<summary><b>Smart client-side caching</b></summary>

In-memory cache, request de-duplication, prefix-based invalidation after every create/update/delete,
per-user cache keys, and debounced month switching. See [docs/cache_architecture.md](docs/cache_architecture.md).
</details>

## 🛠️ Tech stack

| Layer | Stack |
| --- | --- |
| **Frontend** | React 19 · Vite 7 · TanStack Query 5 · Zustand · Tailwind CSS 4 · Framer Motion · Recharts · Vitest |
| **Backend** | Node.js · Express · MongoDB + Mongoose 9 · JWT · Joi · Arcjet · Upstash Redis · Nodemailer · node-telegram-bot-api · Jest |
| **Ops** | Monorepo · ESLint · pm2 · Nginx · GitHub Actions auto-deploy |

## 🚀 Quick start

```bash
# 1. install
cd apps/backend && npm install
cd ../frontend && npm install

# 2. configure: create apps/backend/.env.development.local
#    (variables are listed in apps/backend/README.md)

# 3. run (two terminals)
cd apps/backend && npm run dev     # API on :5500
cd apps/frontend && npm run dev    # app on :5173 (proxies /api to :5500)
```

| Service | Development | Production / preview |
| --- | --- | --- |
| Frontend (Vite) | `npm run dev` → :5173 | `npm run preview` → :4173 |
| Backend | `npm run dev` → :5500 | `npm start` → :4273 |

## 🧪 Tests

```bash
cd apps/backend && npm test        # Jest
cd apps/frontend && npm run test:run   # Vitest
```

## 🚢 Deployment

```mermaid
flowchart LR
    A[push to <code>preview</code>] -->|Deploy Preview| P[barbie.nalanda.online/preview]
    B[merge PR into <code>main</code>] -->|Deploy to server| L[barbie.nalanda.online]
```

Both workflows SSH into the server, `git reset --hard` to the branch, run `npm ci`, build the
frontend, and restart the pm2 process. Secrets (`EC2_HOST`, `EC2_USERNAME`, `EC2_PASSWORD`,
`EC2_PORT`) live in the repository settings. Runtime env files stay on the server.
Details: [docs/PREVIEW_DEPLOYMENT_GUIDE.md](docs/PREVIEW_DEPLOYMENT_GUIDE.md).

## 📚 Docs

- [System architecture](docs/ARCHITECTURE.md)
- [Backend API](docs/api/Backend-api.md) · [Analytics API](docs/api/Analytics-API.md)
- [Cache architecture](docs/cache_architecture.md)
- [Frontend design system](docs/FRONTEND_DESIGN_SYSTEM.md) · [Backend design system](docs/backend_design_system.md)
- [Backend](apps/backend/README.md) · [Frontend](apps/frontend/README.md)
- [PR guidelines](docs/PR_GUIDELINES.md)
