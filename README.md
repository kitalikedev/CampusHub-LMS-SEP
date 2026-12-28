# CampusHub LMS (SEP — Group 2, VNUK)

Integrated Learning Management and Academic Administration System (LMS + SIS) for **Admin**, **Instructors**, and **Students**, built for the Software Engineering Project (SEP) course at **VN-UK Institute for Research & Executive Education (VNUK)**.

- **Schedule:** `16/12/2026 → 06/04/2027` (**13 active weeks** + **3-week Tet break** `27/01/2027 → 16/02/2027`)
- **Jira Space:** `CampusHub Lms (CH)` — 5 Sprints (`14 / 21 / 28` days), 6 Epics, 40 tasks (177 Story Points)
- **Repository:** https://github.com/kitalikedev/CampusHub-LMS-SEP

## Team Members (Group 2)

| Member | Student ID | Role |
|---|---|---|
| Đàm Huỳnh Hoài Nam | `24090022` | Product Owner, Scrum Master, Backend & Architecture Lead |
| Nguyễn Anh Dũng | `24090021` | Frontend & UX Developer |
| Võ Xuân Phú | `240900xx` | Business Analyst, QA & Documentation |

## Tech Stack

- **Backend (`api/`):** FastAPI, Python 3.9+, SQLAlchemy 2, Alembic, MySQL 8 (Docker), Pytest
- **Frontend (`web/`):** Next.js 16 (App Router), React 19, TypeScript 5, Tailwind CSS v4, Axios
- **CI (`.github/workflows/ci.yml`):** Automated `pytest`, `eslint`, `tsc --noEmit`, `check:i18n`, and `next build`

## Repository Structure

```text
CampusHub-LMS-SEP/
├── .github/workflows/ci.yml   # GitHub Actions CI pipeline
├── api/                       # FastAPI backend (Docker MySQL 8 + Alembic + Pytest)
│   ├── src/                   # Backend modules (implemented incrementally from Sprint 1)
│   ├── tests/                 # Unit & API tests
│   ├── docker-compose.yml     # Local MySQL 8 service (campushub_v3)
│   ├── .env.example           # Backend environment template
│   └── requirements.txt       # Python dependencies
├── web/                       # Next.js frontend (implemented incrementally from Sprint 1)
│   ├── src/                   # App Router pages, features, components, i18n
│   └── .env.example           # Frontend environment template
├── docs/
│   ├── plan/                  # PRD, Business Rules, UX Spec, Data Model, Architecture, Test Plan
│   ├── Group2_Proposal_CampusHub_v1.0.docx
│   ├── CampusHub_MasterPlan_ProjectLibre.xml
│   ├── CampusHub_Backlog_Jira.csv
│   └── PROGRESS.md            # Sprint-by-sprint progress tracker
├── AGENTS.md                  # Working agreements for team & AI assistants
└── README.md
```

## Scrum & Git Workflow (Jira ↔ GitHub Issues ↔ PR)

1. Start from an assigned Jira ticket (e.g., `CH-7`, `CH-11`) and its matching **GitHub Issue** (`#<issue>`, titled `[CH-xx] <summary>`). Move the Jira card to **`In Progress`**.
2. Branch off `main` using the Jira key:
   ```bash
   git checkout -b feat/CH-xx-short-description
   ```
3. Commit linking **both** the Jira key and GitHub Issue number so both platforms track every commit automatically:
   ```bash
   git commit -m "CH-xx: concise description (refs #<issue>)"
   ```
4. Push your branch and open a Pull Request into `main`:
   - PR title starts with `CH-xx: ...`
   - PR body includes `Closes #<issue>` (uses `.github/PULL_REQUEST_TEMPLATE.md`)
   - Wait for CI checks and Lead review.
5. After merging into `main`, the GitHub Issue closes automatically — move the Jira card to **`Done`**.

> Do **not** push directly to `main`, and never commit `.env`, `venv/`, `node_modules/`, `.next/`, or `api/storage/`.

## Local Setup

### 1. Database (MySQL 8 via Docker)

```bash
cd api
docker compose up -d
```

### 2. Backend (`api/`, implemented starting Sprint 1)

```bash
cd api
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # fill JWT_SECRET (>= 32 chars)
# From Sprint 1 (CH-11, CH-12):
# python scripts/init_db.py
# python scripts/seed.py
# uvicorn src.main:app --reload --port 5001
```

### 3. Frontend (`web/`, implemented starting Sprint 1)

```bash
cd web
cp .env.example .env.local
# From Sprint 1 (CH-26 / T-21):
# npm install
# npm run dev
```

## Verification Commands

```bash
# Backend tests (once test files are added)
cd api && pytest -q

# Frontend checks (once web/package.json is added)
cd web && npm run lint && npx tsc --noEmit && npm run check:i18n && npm run build
```
