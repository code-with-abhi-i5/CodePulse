# ⚔️ CodePulse (DevBattle)

[![Nexus Spring of Code 2026](https://img.shields.io/badge/Nexus_Spring_of_Code-2026_Winter_Edition-blueviolet?style=for-the-badge&logo=github)](https://nsoc.in/)
[![CI Build & Tests](https://img.shields.io/github/actions/workflow/status/code-with-abhi-i5/CodePulse/ci.yml?branch=main&label=CI%20Tests%20%26%20Build&style=for-the-badge&logo=vitest&logoColor=yellow)](https://github.com/code-with-abhi-i5/CodePulse/actions/workflows/ci.yml)
[![Security Shield](https://img.shields.io/github/actions/workflow/status/code-with-abhi-i5/CodePulse/secret-shield.yml?branch=main&label=Secret%20Shield&style=for-the-badge&logo=securityscorecard&logoColor=green)](https://github.com/code-with-abhi-i5/CodePulse/actions/workflows/secret-shield.yml)
[![Contributors](https://img.shields.io/github/contributors/code-with-abhi-i5/CodePulse?style=for-the-badge&color=blue&logo=github)](https://github.com/code-with-abhi-i5/CodePulse/graphs/contributors)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge&logo=git)](https://github.com/code-with-abhi-i5/CodePulse/pulls)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

[![NSoC'26 Level 1](https://img.shields.io/badge/NSoC'26-Level_1_(3_Pts)-green?style=flat-square)](https://nsoc.in/)
[![NSoC'26 Level 2](https://img.shields.io/badge/NSoC'26-Level_2_(5_Pts)-yellow?style=flat-square)](https://nsoc.in/)
[![NSoC'26 Level 3](https://img.shields.io/badge/NSoC'26-Level_3_(10_Pts)-red?style=flat-square)](https://nsoc.in/)

> 🌟 **Official Participant in Nexus Spring of Code (NSoC / NWoC) 2026 — Winter Edition**  
> A 45-day open-source program where maintainers and contributors collaborate to build real-world software.  
> 📖 **Program Timeline:** 19 Oct – 02 Dec 2026 | 🔗 **Official Portal:** [nsoc.in](https://www.nsoc.in/) | 💬 **Community:** [NSoC Discord Server](https://discord.gg/cUDnU9dup)

## 🌟 Hall of Fame & Contributors Wall

## 1. Project Overview

**CodePulse (branded as "DevBattle")** is a full-stack **GitHub Developer Analytics & Gamification Platform**. It allows developers to:

- **Visualize** their GitHub activity with beautiful charts and heatmaps.
- **Compare** their coding stats against any other developer on GitHub.
- **Compete** via Battles, Leaderboards, and Daily/Weekly Challenges.
- **Level Up** with an XP system, Achievements, and collectible Badges.
- **Track** repositories, commit patterns, and coding habits.

It is designed as a **premium, enterprise-grade** web application with a dark-mode-first aesthetic inspired by Vercel, Linear, and Raycast.

---


## ?? Documentation & Architecture

- [Architecture Overview & Tech Stack](docs/architecture/overview-and-stack.md)
- [Frontend, Backend, Database & Auth](docs/architecture/frontend-backend-auth.md)
- [Folder Structure, Features, Env & Deployment](docs/architecture/structure-and-deployment.md)
- [Full Project Architecture](project_architecture.md)

## 16. Development Setup Guide

### Step 1: Clone the Repository
```bash
git clone https://github.com/code-with-abhi-i5/CodePulse.git
cd CodePulse
```

### Quick Start with Docker (one command)
Requires Docker with Compose v2. From the repository root:
```bash
docker compose -f docker-compose.dev.yml up --build
# or: sh scripts/dev-setup.sh   (Windows: scripts\dev-setup.bat)
```
This starts PostgreSQL 16, Redis 7, Mailpit, the NestJS API and the Next.js app. The backend waits for a healthy database, then runs `prisma migrate deploy` and `prisma db seed` before starting, so the database is ready with no manual steps. Both are idempotent: restarting or re-running `up` will not duplicate data.

- Frontend: http://localhost:3000, API: http://localhost:3001/api/v1, Swagger: http://localhost:3001/api/docs, Mailpit: http://localhost:8025
- Source is bind-mounted, so edits hot-reload. Optional secrets (`GITHUB_TOKEN`, `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `JWT_SECRET`) are read from a root `.env`.
- Stop with `docker compose -f docker-compose.dev.yml down`; add `-v` to also wipe the database.
- Do not run it together with `backend/docker-compose.yml` (same host ports). The manual steps below are still supported.

### Step 2: Install Frontend Dependencies
```bash
npm install
```

### Step 3: Install Backend Dependencies
```bash
cd backend
npm install
```

### Step 4: Configure Environment Variables
Copy the safe templates with `Copy-Item .env.example .env.local` and `Copy-Item backend/.env.example backend/.env`, then fill in your OAuth app and a unique JWT secret.
Create `/.env.local` (frontend):
```env
GITHUB_TOKEN=ghp_your_personal_access_token
NEXT_PUBLIC_API_URL=http://localhost:3001/api/v1
NEXT_PUBLIC_GITHUB_CLIENT_ID=your_github_oauth_client_id
```

Create `/backend/.env` (backend):
```env
DATABASE_URL=postgresql://user:password@host:5432/database
DIRECT_URL=postgresql://user:password@host:5432/database
GITHUB_CLIENT_ID=your_github_oauth_client_id
GITHUB_CLIENT_SECRET=your_github_oauth_client_secret
JWT_SECRET=generate_a_long_random_secret
PORT=3001
APP_URL=http://localhost:3000
SMTP_HOST=localhost
SMTP_PORT=1025
SMTP_SECURE=false
MAIL_FROM=DevBattle <noreply@example.com>
```

For local password-reset email testing, the Docker Compose setup includes Mailpit. Open `http://localhost:8025` after starting Docker to view emails. For production, configure SMTP credentials from your email provider and set `SMTP_SECURE` appropriately. Never commit real credentials.

### Step 5: Start PostgreSQL, Redis, and Mailpit
```bash
cd backend
docker compose up -d
```

### Step 6: Apply the Database Schema
```bash
cd backend
npx prisma generate
npx prisma db push
```

### Step 7: Start the Backend
```bash
cd backend
npm run start:dev        # Starts NestJS on port 3001
```

### Step 8: Start the Frontend
```bash
# From root directory
npm run dev              # Starts Next.js on port 3000
```

### Step 9: Open the App
- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:3001/api/v1
- **Swagger Docs:** http://localhost:3001/api/docs

### Test the Password-Reset Flow
1. Create an account with email and password at `http://localhost:3000/signup`.
2. Visit `http://localhost:3000/forgot-password`, enter that email, and submit.
3. For local Mailpit, open `http://localhost:8025` and click the reset link. For real delivery, configure Gmail/Outlook SMTP above and check the recipient inbox (including Spam/Junk).
4. Choose a new password, then sign in with it. A reset link expires after 30 minutes and cannot be reused.
5. Visiting `/dashboard` without a valid session redirects to `/login`.

---

> [!TIP]
> This document is a living reference. As new features are added (e.g., Commit Sentiment Analysis, Crown Jewel Matchup), this document should be updated accordingly.

---

*Built with ❤️ by [code-with-abhi-i5](https://github.com/code-with-abhi-i5)*
