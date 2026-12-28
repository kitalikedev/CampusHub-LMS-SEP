# PROGRESS — CampusHub LMS (SEP Group 2, VNUK)

> Last updated: **2026-12-28**
> Official Schedule: **`16/12/2026 → 06/04/2027`** (**13 active weeks / 65 workdays** + **3-week Tet break** `27/01/2027 → 16/02/2027`)

## 1. Sprint Plan (Synced with Jira `CH` & ProjectLibre)

| Sprint | Dates | Length | Items | Points | Nam (BE) | Dũng (FE) | Phú (BA/QA) | Status |
|---|---|---|---:|---:|---:|---:|---:|---|
| **Sprint 0 - Planning** | `16/12/2026 – 05/01/2027` | 21d (3w) | 6 | 17 | 3 | 6 | 8 | Active (`CH-7`, `CH-42` Done) |
| **Sprint 1 - Core & Academics** | `06/01/2027 – 26/01/2027` | 21d (3w) | 10 | 44 | 23 | 10 | 11 | Not Started |
| *Tet Holiday 2027* | *`27/01/2027 – 16/02/2027`* | *21d (3w)* | *—* | *—* | *—* | *—* | *—* | *Break* |
| **Sprint 2: Enrollment & Grading** | `17/02/2027 – 09/03/2027` | 21d (3w) | 10 | 55 | 21 | 16 | 18 | Not Started |
| **Sprint 3 - Frontend & Features** | `10/03/2027 – 23/03/2027` | 14d (2w) | 6 | 35 | 11 | 16 | 8 | Not Started |
| **Sprint 4 - UAT & Release** | `24/03/2027 – 06/04/2027` | 14d (2w) | 8 | 26 | 7 | 11 | 8 | Not Started |
| **Total (40 tasks + 6 Epics)** | **`16/12/2026 → 06/04/2027`** | **13w active** | **40** | **177** | **65** | **59** | **53** | |

## 2. Team Workload Summary (incl. 6 Epics)

- **Đàm Huỳnh Hoài Nam** (PO, Scrum Master, Backend & Architecture Lead): 2 Epics (`CH-2, CH-3`) + 14 tasks = **16 items · 65 pts (36.7%)**
- **Nguyễn Anh Dũng** (Frontend & UX Developer): 2 Epics (`CH-4, CH-5`) + 12 tasks = **14 items · 59 pts (33.3%)**
- **Võ Xuân Phú** (BA, QA & Documentation): 2 Epics (`CH-1, CH-6`) + 14 tasks = **16 items · 53 pts (29.9%)**

## 3. Current Status (2026-12-28)

- Clean SEP repository `CampusHub-LMS-SEP` initialized on `main` via merged PR `#41` (`CH-7` / Issue `#1` closed), with GitHub Actions CI (`Backend Checks` + `Frontend Checks`), `main` branch protection, 5 Sprint Milestones, 9 Labels, and 40 GitHub Issues (`#1`–`#40` mapped 1-to-1 with Jira `CH-7`–`CH-46`).
- `Sprint 0 - Planning` extended by +1 week (`16/12/2026 – 05/01/2027`, 21d) and `Sprint 1 - Core & Academics` balanced to `06/01/2027 – 26/01/2027` (21d) — keeping total active time at **13 weeks (65 workdays)** and end date at **`06/04/2027`**.
- Completed in Sprint 0: `CH-7` (`#1`, repo skeleton & CI) and `CH-42` (`#36`, Proposal & ProjectLibre XML). Remaining: `CH-8` (`#2`), `CH-9` (`#3`), `CH-10` (`#4`), `CH-43` (`#37`).
- Legacy prototype (`CampusHub-LMS-`) is kept locally as a reference only; implementation modules will be added cleanly via per-ticket PRs starting Sprint 1 (`06/01/2027`).
