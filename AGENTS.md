# AGENTS.md — Working Agreements (Team & AI)

> Applies to all Group 2 members and any AI assistant working in `CampusHub-LMS-SEP`.

## 1. Project Overview

- **CampusHub LMS (SEP — Group 2, VNUK):** Integrated LMS + Academic Administration portal for Admin, Instructors, and Students.
- `api/`: FastAPI, Python 3.9+, SQLAlchemy 2, MySQL 8 (`campushub_v3`).
- `web/`: Next.js 16 (App Router), React 19, TypeScript 5, Tailwind CSS v4.
- **Source of truth:** `docs/plan/` (start with `00-INDEX.md`). Business rules in `03-BUSINESS-RULES.md` take precedence over code.

## 2. Workflow

Investigate → plan → **review/approve** → implement → verify → PR review → update docs.

- Always require Lead approval before: changing DB schema/migrations, changing authentication/security, adding/upgrading dependencies, deleting large amounts of code, or deleting data.
- Stay strictly within the scope of your assigned Jira ticket (`CH-xx`). Record out-of-scope ideas separately instead of editing unrelated modules.
- Reuse existing components, services, and helpers; do not duplicate logic.

## 3. Coding Conventions

**Backend (`api/`)**
- Python 3.9 compatible: use `Optional[X]` instead of `X | None` in Pydantic models; avoid `match`.
- Layering per `docs/plan/06-ARCHITECTURE.md` §2.2: thin `router.py`; `service.py` checks permissions & BRs and owns transactions; `repository.py` never commits; pure logic lives in `src/domain/`.
- Raise errors via `AppError(code, params)` with codes listed in `03-BUSINESS-RULES.md` §8.
- Store and compute timestamps in UTC (`datetime.now(timezone.utc)`).
- Use `Decimal` with `ROUND_HALF_UP` for grades and GPA (only round final results).
- Every added or updated BR must have automated tests.

**Frontend (`web/`)**
- No hardcoded UI text: use `t("...")` and keep `vi.json` and `en.json` in sync (`npm run check:i18n`).
- Reuse `components/ui`; handle loading, empty, error, and 403 states cleanly.
- Call backend only through `lib/api/client.ts`; render errors by `error.code`.
- Format dates/times in `Asia/Ho_Chi_Minh` via `lib/format.ts`.

## 4. Git, GitHub Issues & Jira Integration

- **Repository:** `https://github.com/kitalikedev/CampusHub-LMS-SEP` (default branch: `main`).
- **Mandatory Issue-per-Ticket:** Every Jira ticket (`CH-xx`) **must** have a matching GitHub Issue (`#<issue>`, titled `[CH-xx] <summary>`).
- **Branch naming:** `feat/CH-xx-short-description`, `fix/CH-xx-...`, `docs/CH-xx-...`.
- **Commit format:** MUST link **both** Jira and GitHub Issue:
  `CH-xx: short description (refs #<issue>)`
  *(e.g., `CH-16: prevent overlapping section enrollments (refs #10)`)*
- **Pull Request rules:**
  - Never push directly to `main`; always open a PR into `main`.
  - PR title **must** start with `CH-xx:` and PR description **must** include `Closes #<issue>` (or `Fixes #<issue>`) so merging automatically closes the GitHub Issue and updates Jira `Development`.
  - Include related FR/BR codes, test/verification results, and UI screenshots if applicable.
- Keep commits incremental per Sprint/ticket so Git history accurately reflects team progress.

## 5. Forbidden Actions

- Committing `.env`, `venv/`, `node_modules/`, `.next/`, `api/storage/`, or real credentials.
- Force-pushing, rewriting shared history, or deleting another member's branch.
- Running destructive DB resets without explicit confirmation.
- Bypassing permission checks or weakening tests just to make CI pass.
- Changing business rules without updating `docs/plan/03-BUSINESS-RULES.md`.
