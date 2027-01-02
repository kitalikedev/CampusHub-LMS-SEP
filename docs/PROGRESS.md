# PROGRESS — CampusHub LMS (SEP Group 2, VNUK)

> Last updated: **2027-01-02**
> Official Schedule: **`16/12/2026 → 06/04/2027`** (**13 active weeks / 65 workdays** + **3-week Tet break** `27/01/2027 → 16/02/2027`)

## 1. Sprint Plan (Synced with Jira `CH` & ProjectLibre)

| Sprint | Dates | Length | Items | Points | Nam (BE) | Dũng (FE) | Phú (BA/QA) | Status |
|---|---|---|---:|---:|---:|---:|---:|---|
| **Sprint 0 - Planning** | `16/12/2026 – 05/01/2027` | 21d (3w) | 7 | 20 | 6 | 6 | 8 | Active (`CH-7`, `CH-42` Done; `CH-8` PR `#47` in review; `CH-9`, `CH-10` branches pushed; `CH-47` 90%) |
| **Sprint 1 - Core & Academics** | `06/01/2027 – 26/01/2027` | 21d (3w) | 10 | 44 | 23 | 10 | 11 | Not Started |
| *Tet Holiday 2027* | *`27/01/2027 – 16/02/2027`* | *21d (3w)* | *—* | *—* | *—* | *—* | *—* | *Break* |
| **Sprint 2: Enrollment & Grading** | `17/02/2027 – 09/03/2027` | 21d (3w) | 10 | 55 | 21 | 16 | 18 | Not Started |
| **Sprint 3 - Frontend & Features** | `10/03/2027 – 23/03/2027` | 14d (2w) | 6 | 35 | 11 | 16 | 8 | Not Started |
| **Sprint 4 - UAT & Release** | `24/03/2027 – 06/04/2027` | 14d (2w) | 8 | 26 | 4 | 11 | 11 | Not Started |
| **Total (41 tasks + 6 Epics)** | **`16/12/2026 → 06/04/2027`** | **13w active** | **41** | **180** | **65** | **59** | **56** | |

## 2. Team Workload Summary (incl. 6 Epics)

- **Đàm Huỳnh Hoài Nam** (PO, Scrum Master, Backend & Architecture Lead): 2 Epics (`CH-2, CH-3`) + 14 tasks = **16 items · 65 pts (36.1%)** *(+ subtask `CH-49`)*
- **Nguyễn Anh Dũng** (Frontend & UX Developer): 2 Epics (`CH-4, CH-5`) + 12 tasks = **14 items · 59 pts (32.8%)** *(+ subtask `CH-50`)*
- **Võ Xuân Phú** (BA, QA & Documentation): 2 Epics (`CH-1, CH-6`) + 15 tasks = **17 items · 56 pts (31.1%)** *(includes shared team planning task `CH-47`, 3 pts, with subtask `CH-51`)*

## 3. Current Status (2027-01-02)

- Reassigned `CH-40` (`#34`, `T-28`, `3 pts`, Sprint 4, under `EP-06` / `CH-6`) from Nam → Phú.
- Reassigned `CH-42` (`#36`, `SEP-01`, `3 pts`, Sprint 0, Done) from Phú → Nam to reflect actual Proposal & ProjectLibre authorship.
- Added shared Sprint 0 team planning task `CH-47` (`#43`, `SEP-06`, `3 pts`, In Progress, under `CH-1`, primary Assignee: **Phú**, keeping 3 subtasks: `CH-49` Nam, `CH-50` Dũng, `CH-51` Phú) for User Story & Product Backlog documentation (`65 / 59 / 56 pts` = `36.1% / 32.8% / 31.1%`, total `180 pts`, spread `5.0%`).
- Clean SEP repository `CampusHub-LMS-SEP` initialized on `main`, with GitHub Actions CI (`Backend Checks` + `Frontend Checks`), `main` branch protection, 5 Sprint Milestones, 9 Labels, 41 GitHub Issues (`#1`–`#40`, `#43` mapped 1-to-1 with Jira `CH-7`–`CH-47`), and all 3 collaborators active (`@kitalikedev`, `@Nad1406`, `@vxphuswe`).
- `Sprint 0 - Planning` extended by +1 week (`16/12/2026 – 05/01/2027`, 21d) and `Sprint 1 - Core & Academics` balanced to `06/01/2027 – 26/01/2027` (21d) — keeping total active time at **13 weeks (65 workdays)** and end date at **`06/04/2027`**.
- **Sprint 0 live status (`2027-01-02`, synced into `CampusHub_MasterPlan_ProjectLibre.xml` `% Complete` & `StatusDate`):**
  - Done (100%): `CH-7` (`#1`, repo skeleton & CI), `CH-42` (`#36`, Proposal & ProjectLibre XML).
  - In Review / In Progress: `CH-8` (`#2`, PR `#47` open with green CI, awaiting Lead review), `CH-9` (`#3`, branch `docs/CH-9-asis-bpmn-erd` pushed, awaiting minor ERD/title block edits + PR), `CH-10` (`#4`, branch `docs/CH-10-asis-sequence-class` pushed, awaiting `ISS-02` Note/title block edits + PR), `CH-47` (`#43`, draft `.docx` files ~95% complete with Phú's MSSV `24090006` & email filled, awaiting Dũng's email + team review & PR).
  - Not Started (0%): `CH-43` (`#37`, Dũng — UI/UX wireframes & VNUK design system).
- Legacy prototype (`CampusHub-LMS-`) is kept locally as a reference only; implementation modules will be added cleanly via per-ticket PRs starting Sprint 1 (`06/01/2027`).
