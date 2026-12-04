<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img src="./assets/header-dark.svg" width="100%" alt="Chirag Thathi, full-stack software developer" />
</picture>

<br/>

I turn slow, manual business processes into fast, reliable software, and then keep it running.
Final-year MCA at VIT Vellore. Below are three systems I designed, built and run in production, and the problems that made them interesting.

<br/>

## Tech stack

<sub><b>LANGUAGES</b></sub><br/>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,js,java,py&theme=dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=ts,js,java,py&theme=light" />
  <img src="https://skillicons.dev/icons?i=ts,js,java,py&theme=dark" alt="Languages: ts, js, java, py" />
</picture>

<sub><b>FRONTEND</b></sub><br/>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=react,tailwind,vite,html,css&theme=dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=react,tailwind,vite,html,css&theme=light" />
  <img src="https://skillicons.dev/icons?i=react,tailwind,vite,html,css&theme=dark" alt="Frontend: react, tailwind, vite, html, css" />
</picture>

<sub><b>BACKEND</b></sub><br/>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=nodejs,nestjs,express,prisma&theme=dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=nodejs,nestjs,express,prisma&theme=light" />
  <img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,prisma&theme=dark" alt="Backend: nodejs, nestjs, express, prisma" />
</picture>

<sub><b>DATA</b></sub><br/>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=postgres,mongodb&theme=dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=postgres,mongodb&theme=light" />
  <img src="https://skillicons.dev/icons?i=postgres,mongodb&theme=dark" alt="Data: postgres, mongodb" />
</picture>

<sub><b>CLOUD &AMP; DEVOPS</b></sub><br/>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=docker,aws,azure,vercel,git,github,linux&theme=dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=docker,aws,azure,vercel,git,github,linux&theme=light" />
  <img src="https://skillicons.dev/icons?i=docker,aws,azure,vercel,git,github,linux&theme=dark" alt="Cloud &amp; DevOps: docker, aws, azure, vercel, git, github, linux" />
</picture>

<sub><b>Also:</b> TanStack Query · AG Grid · Caddy · Render · Microsoft Graph · SharePoint · Google Sheets API · WhatsApp Cloud API · Power BI</sub>

<br/>

## OrgFlow

**Employee performance and operations platform** · <sub>TypeScript · NestJS · React · PostgreSQL · Prisma · Docker · AWS</sub>

**The problem.** Monthly performance reports were consolidated and scored by hand in Excel, and approvals went back and forth by email. Parts dispatch between four departments (Service → Admin → Finance → Dispatch) ran on phone calls and handwritten memos (IOMs).

**The design.** A modular monolith on a NestJS REST API. Each workflow (performance reports, parts dispatch, leads, forms) is its own module. Approvals run as a state machine (Employee → RM → Admin), and every change lands in an audit trail.

```mermaid
flowchart LR
  UI["React SPA<br/>code-split"] -->|HTTPS| C["Caddy"]
  C --> API["NestJS API<br/>modules + state machine"]
  API -->|Prisma| DB[("PostgreSQL<br/>triggers")]
  DB --> AUD["Audit trail"]
```

**Hard problems**

- **Lost updates.** Two managers editing the same plan would overwrite each other. Rows carry a version, and a stale write is rejected instead of silently winning.
- **Approved means final.** The app alone couldn't guarantee that, so PostgreSQL triggers block edits to approved records, whatever code path tries.
- **Duplicate numbering under load.** Concurrent submissions could take the same sequence number; advisory locks serialize just that step.
- **Fair scores for partly done work.** Weighted scoring credits partial progress (50% done on a 20% task counts as 10%), replacing hand-built Excel formulas.
- **Fresh data without wasted reads.** Background refresh is throttled to cut unnecessary database reads, and pages are code-split to load faster.

**Outcome.** Managers and HR no longer spend 1–3 days a month consolidating and scoring reports in Excel. Parts dispatch is a tracked workflow where each department sees what's waiting on it, instead of 1–2 days of phone and email follow-up, and the ~15-minute handwritten IOM is now generated, numbered and printed in one click. Every returned part is linked to its original dispatch.

<br/>

## Tender Tracking System

**Government tenders from capture to closure** · <sub>TypeScript · Node.js · Express · React · AG Grid · PostgreSQL · Microsoft Graph</sub>

**The problem.** The team ran everything from a shared Excel workbook. Every edit rewrote the file (a 2–5 s wait), and copying new tenders in by hand caused duplicates and missed changes.

**The design.** I moved the source of truth from Excel to PostgreSQL with an append-only history, and kept Excel as a nightly export so nobody lost their familiar file. New tenders are pulled from SharePoint through Microsoft Graph, and exports run in a worker thread so they never block users.

```mermaid
flowchart LR
  SP["SharePoint<br/>Graph API"] -->|eTags| SYNC["Idempotent sync<br/>row fingerprints"]
  SYNC --> API["Node.js / Express"]
  API -->|write-ahead journal| DB[("PostgreSQL")]
  DB -->|delta sync| GRID["React + AG Grid"]
  DB -.->|nightly| XL["Excel export"]
```

**Hard problems**

- **Crash-safe saves.** Writes go to a write-ahead journal first (fsync), which is replayed on restart, so a crash mid-save loses nothing.
- **Sync without duplicates.** Each row has a content fingerprint, so re-running the import is a no-op instead of creating duplicates.
- **Don't clobber open files.** SharePoint eTags make the sync back off when someone has the file open or has changed it.
- **Many editors, one grid.** Delta sync with row versions keeps every user's grid current and rejects conflicting edits.

**Outcome.** 1–2 hours a day of manual sheet work gone: new tenders and corrigenda arrive automatically, and changed due dates, EMD amounts and quantities are flagged as old → new values for staff to review. EMD deposits are tracked automatically, reversed if a bid is withdrawn and followed up for refund after 30 days. Edits went from a 2–5 s wait to instant, and SharePoint uploads dropped from up to 720 a day to one nightly backup.

<br/>

## ServiceFlow

**Service ticketing for field engineers** · <sub>React · Node.js · Express · Google Sheets API · WhatsApp Cloud API</sub>

**The problem.** Logging a service call meant looking up the customer in one sheet, typing the details into another, then phoning the engineer and the customer. Each ticket took 3–4 minutes.

**The design.** Staff enter only the machine number. The API looks up the customer and machine, creates the ticket, and sends WhatsApp messages to the customer and the assigned engineer. The data stays in the Google Sheets the team already used, so there was nothing new for them to learn.

```mermaid
flowchart LR
  UI["React<br/>Vercel"] -->|REST| API["Node.js API<br/>Render"]
  API -->|machine look-up| GS[("Google Sheets")]
  API -->|templates| WA["WhatsApp Cloud API"]
  WA -->|happy code| CL["OTP-verified closure"]
```

**Hard problem**

- **Proof the work was done.** When service starts, the customer gets a 4-digit code on WhatsApp. The engineer can close the ticket only by entering that code.

**Outcome.** Ticket creation went from 3–4 minutes to 20–30 seconds, and customers and engineers get WhatsApp updates automatically instead of phone calls.

<br/>

## Now

- Final year of my MCA at VIT Vellore
- Maintaining and extending these three apps
- Looking for full-time software engineering roles

<br/>

## GitHub activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=chiragthathi&theme=github_dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=chiragthathi&theme=github" />
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=chiragthathi&theme=github_dark" width="100%" alt="GitHub profile details" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=chiragthathi&theme=github_dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=chiragthathi&theme=github" />
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=chiragthathi&theme=github_dark" width="49%" alt="GitHub stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=chiragthathi&theme=github_dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=chiragthathi&theme=github" />
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=chiragthathi&theme=github_dark" width="49%" alt="Most committed languages" />
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=chiragthathi&hide_border=true&background=0D1117&stroke=30363D&ring=A78BFA&fire=22D3EE&currStreakNum=E6EDF3&currStreakLabel=A78BFA&sideNums=E6EDF3&sideLabels=9CA3AF&dates=6B7280" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=chiragthathi&hide_border=true&background=FFFFFF&stroke=D0D7DE&ring=7C3AED&fire=0891B2&currStreakNum=1F2328&currStreakLabel=7C3AED&sideNums=1F2328&sideLabels=57606A&dates=8C959F" />
    <img src="https://streak-stats.demolab.com?user=chiragthathi&hide_border=true&background=0D1117&stroke=30363D&ring=A78BFA&fire=22D3EE&currStreakNum=E6EDF3&currStreakLabel=A78BFA&sideNums=E6EDF3&sideLabels=9CA3AF&dates=6B7280" width="100%" alt="GitHub contribution streak" />
  </picture>
</p>

## Contribution snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/chiragthathi/chiragthathi/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/chiragthathi/chiragthathi/output/snake.svg" />
  <img src="https://raw.githubusercontent.com/chiragthathi/chiragthathi/output/snake.svg" width="100%" alt="Contribution graph being eaten by a snake" />
</picture>

<br/>

<p>
  <a href="https://thathichirag.vercel.app/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/chirag-thathi-1b964225b"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:thathichirag00@gmail.com"><b>Email</b></a>
  &nbsp;&nbsp;<sub>Employee of the Month ×2 · Microsoft Certified: Azure Fundamentals</sub>
</p>

<p align="right"><img src="https://komarev.com/ghpvc/?username=chiragthathi&label=profile%20views&color=7c3aed&style=flat" alt="Profile views" /></p>
