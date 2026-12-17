# 10. Progress log (what has actually been done)

Newest state first. The plan is in `06_build_plan.md`; this file records what happened, what was verified, and
what comes next. Update it after every build step, then commit, push, and mirror `handoff/` to Downloads.

## Next step

**Step 2 of the build plan: requirements** (pick exact versions, create `.venv`, check the wheels for the three
Python versions), then steps 3–6 (the API code, scripts, README).

## Step status

| # | Step | State | Notes |
|---|---|---|---|
| 0 | Approval and open items O1–O12 | **Done** 2026-12-17 | Rounds 5–8 in `04_decisions_log.md` |
| 1 | Fork, clone, branch | **Done** 2026-12-17 | See below |
| 2 | Requirements | Not started | |
| 3 | Config and DB layer | Not started | |
| 4 | Schemas, security, routes | Not started | |
| 5 | Scripts | Not started | |
| 6 | Docs (README, `.env.example`, `.gitignore`) | Not started | |
| 7 | Bring up MySQL and smoke test | Not started | MySQL 8.4 is installed but **not initialised yet** (no data folder, no Windows service) |
| 8 | Postman collection + Newman run | Not started | |
| 9 | Firmware (two sketches) + compile check | Not started | |
| 10 | Wokwi demo | Not started | Needs the user at the browser |
| 11 | Real board | Not started | Needs the hardware |
| 12 | Deliver | Not started | O13 and O14 still to ask |

## Session 2: 2026-12-17, laptop SP-HP-LT92

### Setup
- Read the whole handoff folder; found the laptop differs from the first PC (details in
  `03_environment_and_research.md`).
- Asked four rounds of questions (R5–R8); answers recorded verbatim in `04_decisions_log.md`.
- Installed with winget (all approved by decision R5-3):

  | Tool | Version | Result |
  |---|---|---|
  | GitHub CLI | 2.108.0 | Installed on the second try. The first try failed with installer error 1618 (another Windows installation was running at that moment) |
  | Node.js LTS | 26.15.1 | Installed (`C:\Program Files\nodejs`) |
  | MySQL Server | 8.4.9 | Installed (`C:\Program Files\MySQL\MySQL Server 8.4`). Files only: no data folder and no service yet |
  | MySQL Workbench | 26.10.0.1 | Installed |
  | Arduino CLI | 1.6.0 | Installed (`C:\Program Files\Arduino CLI`). The ESP32 core is not installed yet |
  | cloudflared | 2026.12.1 | Installed (`C:\Program Files (x86)\cloudflared`) |

- GitHub CLI signed in as `danieleorozco` with a device code the user approved in the browser.

### Step 1: fork, clone, branch
- Fork created: https://github.com/danieleorozco/Backend_API_EstacionMet (public, forked from the instructor's repo).
- Cloned to `C:\Users\Daniel.Orozco\Documents\GitHub\vibecode_proj\Backend_API_EstacionMet`.
- `origin` = the fork (https). `upstream` = the instructor's repo, fetch only (push URL disabled).
- Repo-local git identity and credential helper set (nothing global changed).
- Branch `sem5-mysql-jwt` created from `main` at commit `0ff72b8`, the same commit as the snapshot in `reference/`.
- This handoff folder copied into the fork as `handoff/` and updated (README, 03, 04, 05, 06, 07, RESUME_PROMPT,
  this file).
