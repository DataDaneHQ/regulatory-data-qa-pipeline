![title banner](00-resources/cprg_qa_banner.png)

<br>

Replaced a manual, spreadsheet-based review of energy retailer submissions with an audited R pipeline. QA turnaround fell from 12–15 days to 3–5.

*This is a case study of a production pipeline at the Essential Services Commission. The full code is internal; the snippets are sanitised and abridged.*

## At a glance

|                           |                                                                                                                                                                            |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Role**            | Sole designer, developer and tester. Wrote the documentation, built the GitHub repo and set the team's AI documentation standard.                                          |
| **Organisation**    | Essential Services Commission (ESC), Victoria                                                                                                                              |
| **Timeframe**       | Started Q2 FY2025-26 (Oct–Dec 2025). Four versions since then. The 2026-27 Q1 scope went from requirements to production in 4 weeks.                                      |
| **Stack**           | R (tidyverse, arrow, DBI/odbc, readxl, openxlsx, rmarkdown, Shiny/miniUI, Microsoft365R), Azure SQL, SharePoint, GitHub                                                    |
| **Stakeholders**    | Regulatory analyst (runs the pipeline and corresponds with retailers), line manager and Data Architect (requirements, Azure design), team manager (vision for the outcome) |
| **Scale**           | 61 licensed retailers, all of which must submit every quarter. 84 automated checks: 32 file-structure and 52 business-logic.                                               |
| **Headline result** | QA turnaround cut from 12–15 days to 3–5; about 270 analyst hours saved a year                                                                                           |

---

<br>

## Problem

Every quarter, every energy retailer licensed in Victoria must report how it is treating its customers, even if it has no customers yet (a "nil report"). The figures cover customer numbers, people in financial hardship, disconnections for non-payment, call centre performance and more. The ESC checks this data before publishing it on its [energy market dashboard](https://www.esc.vic.gov.au/electricity-and-gas/victorian-energy-market-reporting-hub/victorian-energy-market-insights/energy-market-dashboard).

Before this project, the checking was done entirely by hand. An analyst opened each retailer's Excel file and worked through large, formula-heavy checking workbooks, drawing on data from SharePoint, an Access database, Azure and a data cube. That caused four problems:

- **No consistent standard.** There was no clear line between a submission that passed and one that failed. The outcome depended on who did the review.
- **Prone to human error.** Manual review didn't catch the same problems every time.
- **Slow.** The final tables took 12–15 days to update, which held up downstream reporting.
- **One person.** The process relied on one analyst's knowledge and time.

---

<br>

## The Build

### What it does

An analyst opens a small control panel, picks the financial year and quarter, then clicks Run. The pipeline downloads every retailer's submission and runs 84 checks: first that each file is laid out correctly, then that the numbers make sense together. Every problem it finds goes into a shared log, and each retailer is marked **pass** or **fail** under the same documented rules every time. Each retailer gets a return template with the reason for each failure written in, along with the months it failed in, ready to send back. The pipeline also produces reports showing what changed when retailers resubmitted. Data from retailers who passed is uploaded to the database, and the preliminary reporting table is rebuilt automatically. People step in only at deliberate checkpoints, for example to confirm before anything is uploaded.

<img src = "00-resources/control_panel.png" alt = "Shiny control panel: quarter selection, run options and test switch" width = "100%">

*The control panel the analyst uses to start every run.*

### How it works

https://github.com/user-attachments/assets/87dd03e8-88a0-4458-8ff7-d894a686d4a6

The pipeline is 13 files: nine R scripts, three R Markdown report templates and a Shiny control panel. An orchestrator runs them in order and passes data between stages as Feather files.

**Key design decisions**

- **One orchestrator, with checks before anything runs.** The orchestrator stops straight away if a package is missing or a control panel value is invalid. When a script fails, it reports which script and why, then halts. It also decides which report to build, and skips the final fact-table update unless the upload actually completed.
- **A shared audit log as the single source of truth.** Every issue from every run in a quarter goes into one Azure table, and only issues not already there are added. That lets several people run the pipeline without duplicating the log ([see snippet](01-snippets/01-shared-audit-log.md)).
- **Pass/fail decided per retailer, on their latest file.** Each issue has a severity, and documented rules decide which severities fail a retailer. Routing looks at each retailer's latest submission, so part of a retailer's data is never uploaded while the rest is held back ([see snippet](01-snippets/02-pass-fail-routing.md)).
- **Catching data that would otherwise disappear quietly.** Real submissions have duplicate month headers, text in number cells and merged cells. Without checks, all three lose data on import with no error. The file-structure checks catch them before import ([see snippet](01-snippets/03-silent-data-loss-checks.md)).
- **Analysts' rules turned into readable, consistent code.** The month-level logic checks share one pattern, and every check records its own calculation in plain text, so the audit log reads without opening the script. A few checks fix unambiguous problems automatically and log what they changed.
- **Feedback written for the people who read it.** Each failed check becomes one plain line in the retailer's return template, with the months it failed in, so the analyst reviews ready-written comments instead of raw results. Templates are published to SharePoint only once every one has been built ([see snippet](01-snippets/04-retailer-ready-feedback.md)).
- **Stored procedures listed as configuration, safe for test runs.** The post-upload database procedures are listed as configuration, with parameters bound rather than pasted into SQL. A test run can't rebuild a production table, and a failure tells the operator exactly what has and hasn't run ([see snippet](01-snippets/06-stored-procedure-runner.md)).
- **One switch between test and production.** A single tick box sets both the SharePoint folders and the Azure audit and snapshot tables. It lets me test changes and new builds safely, lets staff do mock runs for training, and makes sending a test run to production far less likely than the two separate manual switches it replaced.
- **A control panel that stops unsafe choices.** Linked tick boxes set or clear dependent options as the user clicks, so a test run can't rebuild production tables, and every rule is checked again on Confirm & Run ([see snippet](01-snippets/05-control-panel-safeguards.md)).
- **A documentation wiki, built to a team standard I created.** An overview, a context doc and a decision log recording every design choice and its trade-off, plus sanitised script copies so the team can work on the pipeline with AI tools without exposing internal systems. Much of it is built and maintained with custom Claude skills that generate the wiki, flag what needs updating after code changes, and audit it for stale or conflicting content.

**Constraints**

- R was mandated; the team works in RStudio and VS Code.
- The Data Architect owns the Azure schemas and the stored procedures, so the pipeline calls them rather than changing them.

### Companion pipeline: historical resubmissions

A second, fully independent pipeline handles retailers who resubmit revised data for *past* quarters. It compares their files against what is already in Azure and uploads only the rows that differ. It has its own control panel, orchestrator and test switch, and follows the same SharePoint and Azure connection pattern as the main pipeline.

---

<br>

## Results

- **About 270 analyst hours saved a year.** The manual process took 12–15 working days a quarter; the pipeline takes 3–5. On a typical quarter, that frees roughly 7–8 working weeks of analyst time a year. When no retailer resubmissions are needed, the full QA takes about half a day.
- **Faster than expected.** During the trial runs, my manager said the process was far quicker than he'd hoped.
- **Where the 3–5 days go.** A timed, production-like trial run:
  - **Day 1:** the analyst corrected 64 failed file-structure checks across 43 retailer submissions in 1.5 hours, then started on the return templates.
  - **Day 2:** the analyst finishes the return templates.
  - **Day 3:** retailers have until close of business to return their revised templates.
  - **Day 4:** rerun the pipeline, and the quarter is done.
- **Review effort focused where it's needed.** In the trial run, 23 of 61 retailers failed logic checks, so the analyst reviewed 23 return templates instead of all 61. The analyst does no calculations. For each flagged item, they decide whether it's a known edge case that can be accepted, a simple fix that's safe to make in-house, or something to send back to the retailer for revision.
- **[TO CONFIRM: number] failed checks caught automatically in 2026-27 Q1.** Every one is recorded in a shared audit log that persists across runs and users.
- **One standard for everyone.** Pass and fail are decided by documented rules, applied the same way to all 61 retailers, every run.
- **Fresher data for the rest of the Commission.** The preliminary reporting table is rebuilt on every upload during the quarter. Under the old process, the final tables took 12–15 days to update.
- **No longer a one-person process.** The line manager has run the pipeline himself several times, and staff have completed timed trial runs in test mode.

---

<br>

## Skills demonstrated

| Skill                                  | Type          | Evidence in this project                                                                                                                                                                                            |
| -------------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Requirements analysis                  | Business      | Turned the check definitions from the regulatory analyst and line manager into automated logic checks, added more checks as I learned the process, and confirmed intent at quarterly design meetings and follow-ups |
| Process discovery                      | Business      | Designed the file-structure checks myself, from faults found in past retailer submissions                                                                                                                           |
| Scope definition                       | Business      | Separated QA from insight work, so the pipeline's job is clean, approved data ready for insight work                                                                                                                |
| Stakeholder management                 | Collaboration | Balanced the team manager's vision, the line manager's data architecture requirements and the regulatory analyst's day-to-day needs across four versions                                                            |
| Change management and training         | Collaboration | Ran training, documentation, presentations and walkthroughs at every version, kept the existing checking sheets in v2 to ease the transition, then designed timed, production-like trial runs                       |
| Data pipeline engineering              | Technical     | Built a 13-file R pipeline (an orchestrator, eight stage scripts, three R Markdown reports and a Shiny control panel) with Feather hand-offs between stages, conditional routing and checkpoints                    |
| Data quality engineering               | Technical     | Built checks for silent data loss (merged cells, duplicate month headers, non-numeric values) and safe auto-fixes that log what they change                                                                         |
| SQL and Azure integration              | Technical     | Shared audit log with de-duplication, timestamped snapshot tables with explicit column types, and stored-procedure calls with bound parameters                                                                      |
| Tool and UX design                     | Technical     | Shiny control panel with linked tick boxes that prevent unsafe combinations (e.g. a fact table update on a test run)                                                                                                |
| Documentation and knowledge management | Business      | Wrote the README, quick start guide, SOP, the wiki and the decision log, and set the team's standard for documenting projects for AI tools                                                                          |

---

<br>

## Lessons learned and next steps

- **Adoption is the real measure of success.** Working code wasn't enough on its own. What got the pipeline adopted:

  - training, documentation, presentations and walkthroughs at every version
  - a bridging version that carried the existing checking sheets to ease the transition
  - a clear scope, with QA producing clean, approved data and insight work kept separate, afterwards
  - retiring the manual checking path
  - timed mock trial runs showing how long the process takes when it's followed as documented

  Next time I'd set adoption as a success measure from day one and agree a cut-over date for the manual process before the first version goes live.
- **Next: the CPRG revision.** The coming guideline revision brings new indicators, new thresholds, removed indicators and a new template.

---

<br>

## Code snippets

1. [Shared audit log: net-new issues only](01-snippets/01-shared-audit-log.md): lets several people run the pipeline without duplicating the issue history.
2. [Pass/fail routing on the latest submission](01-snippets/02-pass-fail-routing.md): the one consistent rule that decides who passes, and why each failure happened.
3. [Catching silent data loss before ingest](01-snippets/03-silent-data-loss-checks.md): duplicate month headers, merged cells and non-numeric values.
4. [Turning issues into retailer-ready feedback](01-snippets/04-retailer-ready-feedback.md): readable check comments with failed months, published only once every template is built.
5. [Control panel safeguards](01-snippets/05-control-panel-safeguards.md): linked tick boxes and a confirm-time backstop that stop unsafe run options.
6. [Config-driven stored-procedure runner](01-snippets/06-stored-procedure-runner.md): parameterised, test-safe database procedures with clear failure reporting.

---

<br>

## Confidentiality note

Code excerpts are sanitised and abridged; internal system names, data and colleague details have been removed or anonymised.

---

<br>

*Built by [Dane Tipene](https://github.com/DataDaneHQ) · Analytics & Automation Engineer · Portfolio*
