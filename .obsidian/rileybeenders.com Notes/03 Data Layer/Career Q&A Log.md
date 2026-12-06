---
tags: [data, content, resume]
---

# Career Q&A Log

`data/career-qa/qa-log.json` is the running history of career questions put to Riley (by a resume review, a recruiter, or an agent) and Riley's answers. Added 2026-10-20 after the `grill-my-resume` run on the Disney Program Engineer resume (application 023).

The site does not import it, and it is not in the Studio's `FILES` map, so edit it by hand. Its readers are the resume procedures: `create-custom-resume-pdf` treats every `answered` or `partial` entry as evidence like any other `data/**/*.json` file, and `fix-my-resume` checks it before asking Riley for a fact, appends new questions as `open`, and records answers (see [[Repository Agent Skills]]).

## Shape

`{ about, statusValues, entries[] }`. Each entry:

- `id`: `YYYY-MM-DD-NN`, the date asked plus a sequence number.
- `asked` / `answered`: ISO dates; `answered` is `null` while open.
- `status`: `open` (asked, no answer yet), `partial` (answered in part; the gap is in `notes` and the follow-up is its own `open` entry), or `answered`.
- `source`: what asked it, e.g. `grill-my-resume, application 023 (Disney Program Engineer)` or `follow-up to 2026-10-20-04`.
- `topics[]`: short tags (budgets, ERP, proposals, ...).
- `question`, optional `clarification` (added when Riley asked what a question meant), `answer` (`null` while open), `notes`, and `usedIn[]` (the resume HTML sources and site data files the answer was used in).

## Writing rules

Answers are Riley's facts, rewritten in correct, professional first-person prose: spelling and grammar fixed, never copied verbatim, and never extended beyond what Riley said. Unanswered questions stay in the log so they are not asked twice and show up as known gaps.

## Public repo

The site does not import this file, but the repository is public, so everything in it can be read on GitHub. Facts Riley holds back (specific production figures, unreleased plans, anything marked private) go in the git-ignored `private/` folder, never here, in `output/`, or in this vault.

## Current state (2026-11-14)

64 entries: 34 answered, 17 partial, 13 open. The first set, from 2026-10-20, covers project budgets and unit-cost tracking in Business Central; customer proposals, scopes, and estimates at Filament Innovations plus the monthly USA review at Proteor; the Business Central implementation (2,000+ items, 150+ products, five weeks); ICARUS-Lite unit goals (60 for 2025, 100 for 2026, so `partial`, since they are goals rather than results); CTO updates to the CEO and company. Units delivered against each year's goal were answered privately on 2026-12-06 and are held in git-ignored `private/career-evidence.md`; Riley's rule is that direct unit numbers never appear on the site or resumes, so they are not asked again. Other open follow-ups include which Filament role the proposal work belongs to, typical budget size and project count, and the Business Central go-live date and team. The 2026-11-06 entries cover ExtrusionStudio (label waste and how it was estimated, the laser-to-spool offset, go-live, the server move, what the data supports), the subject-matter-expert role, the HOA treasurer role, the 2026 inventory count, the offline control screen, and a question asking for examples of off-hours work, now `partial` (vendor work regularly runs into nights and early mornings; no dated example yet). The 2026-11-07 entries, from the application 024 COTS review, record that Proteor's Business Central is the Microsoft-hosted online version on Azure (cloud SaaS support, not Azure administration) and that Riley also supports Siemens PLCs on the extrusion lines, Duet3D controllers, and Mean Well power supplies, which were added to `skills.json` the same day. The application 024 grill added seven more: the ExtrusionStudio packing-bench rollout fix (`partial` until Riley retests 1440p at 100% scaling on 2026-11-09; recorded as go-live troubleshooting, never an outage), no unplanned outage during production since go-live, incident reports written for leadership but not yet for customers, GitHub plus Kanban boards in Microsoft Teams (no JIRA, Scrum, or ServiceNow), the Business Central contact at Proteor headquarters in France (no Microsoft partner or SLA), and Business Central use by the 10 to 15 people at the facility plus 10 to 30 at other Proteor locations. The off-hours entry (2026-11-06-12) now also records Riley working past the 7 a.m. to 4 p.m. day, remotely or at the shop; it stays `partial` without a dated example. Storage and backup work (2026-11-07-07) is open, so resumes leave "storage" out.

The answered facts reached the 023 resume and, on 2026-10-20, `data/home/experience.json` (see [[Career Content]]); the 2026-11-06 answers reached `data/home/experience.json` and `data/projects/projects.json` the same day, and the 2026-11-07 ExtrusionStudio answers reached `data/projects/projects.json` and the 024 resume. The Filament-era proposal work waits on open question 2026-10-20-08 before it goes on the site.

The twelve entries from 2026-11-14 (`2026-11-14-01` to `-12`) come from an interview about Riley's recent AI work for application 028 (Disney Forward Deployed Product Engineer). They record the AI tools in use (Claude, Claude Code, Cursor with Grok, GitHub Copilot on personal projects, Microsoft Copilot in Outlook, local models in LM Studio); an ICARUS-Pro hardware update for EU/CE conformity whose coordinating scripts were written with AI help; AI-assisted blower airflow simulation in OpenFOAM and ParaView (early R&D, no measured result); a part reworked with an organic structure for 16.2% less material and a 21.29% lower quoted price per part on a 200-unit MJF order; how the work is validated (code through CI/CD, parts and 3D files through staged human review); and the standing rule that Riley reviews any Proteor-named copy before it is committed or sent (`-08`). The ExtrusionStudio move to enterprise server hardware, its planned machine-manufacturing features, and the LLM feature in development on that branch (`-05`, `-12`) stay off the site until they are running. These answers reached `data/home/experience.json` and `data/home/skills.json` the same day (see [[Career Content]]).

The 2026-12-06 entries come from the application 030 review (Formlabs Senior Advanced Manufacturing Manager). They record how the ICARUS-Lite assembly-time reduction was achieved (two to three people each on a separate sub-assembly, the bulk of the wiring completed ahead of time, several units built at once; the published 80% figure stays and the build hours are held privately, `2026-10-20-19` and `2026-12-06-03`); that Riley directs engineering staff through design reviews while performance reviews sit with the manager (`2026-11-07-11`, kept free of headcount); daily work with overseas manufacturers across time zones, including video calls during the early magnetic linear motion integration (`-01`); that the fabricated aluminum panels are sheet metal, made by the same processes as the steel parts (`-02`); and that the ICARUS-Lite does not switch between 120 VAC and 240 VAC automatically: the user sets the voltage before first plugging in, and the machine ships with warning stickers over the power button and the power input module plus a notice on its nameplate, which is custom to each machine and holds its serial number (`-04`; the nameplate detail is documentation only). Entry `-05` records that Riley implemented and built the cloud connection now on every machine (updates, remote monitoring and viewing, more personalized support, use from another network), where earlier machines had none; `data/home/experience.json` still words the ProteorPrintOS work as "assisted", so the site copy waits on Riley's review. Entry `-06` records that ballscrews limited travel speeds on the larger printers and that linear motors raised travel-move speed to roughly 6.7 times; the underlying speeds are held privately. These answers reached the 030 resume, cover letter, and application answers; none has been added to the site data.

## Related

- [[Career Content]]
- [[Data Layer and Types]]
- [[Repository Agent Skills]]
- [[Job Application Tracker]]
