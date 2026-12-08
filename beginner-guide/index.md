# Wildlife Camera Traps – Beginner Guide (start to end)

A step-by-step guide for a team of **four complete beginners** doing the evaluated team task
*"Wildlife Monitoring with Camera Traps"* (Information Systems Development, WS 26/27, Hochschule Aalen).

> **The question you must answer:** *Should the hiking trail at Waterhole North (Wasserloch Nord) be closed in spring?*
> You build the information system that stores the camera-trap data, and you present a recommendation backed by data.

## Our decisions (record them in the README in week 1)

| Topic | Decision |
|---|---|
| Variant | **Variant 2 – web app**: FastAPI REST API + FastAPI/Jinja2/HTMX web pages |
| Database | PostgreSQL 17 in Docker |
| R analysis | R with DBI + RPostgres, ggplot2, Quarto report, testthat, renv |
| Extensions (need ≥ 5 for a team of 4) | **E1** edit/delete/protect (A, B) · **E2** plausibility ranges (C) · **E4** hiker counts (C) · **E5** observer entity (A) · **E8** count model for question 3 (D) · **E9** web variant with REST API (B, C) |
| Optional only if time is left | E3 thumbnails, E6 map (B), E7 Shiny (D) |

**Why web and not desktop?** One `docker compose up --build` starts everything, which makes the fresh-start
demo trivial. The REST API comes with automatic documentation at `/docs`, and E9 counts as an extension.

## Roles

| Role | Person | Owns | Infrastructure building block |
|---|---|---|---|
| **A** | Database & data access | `db/schema.sql`, `db/seed.sql`, `app/repository.py`, `app/db.py`, `app/models.py`, `tests/test_repository.py` | `db` service in `compose.yaml`, volume, `.env.example` |
| **B** | Application & UI | `web/` (pages, templates, static), `tests/test_ui_logic.py` | `docker/web.Dockerfile` + `web` service |
| **C** | Import, validation, logic & CI | `app/validation.py`, `app/importer.py`, `app/services.py`, `app/api/`, `tests/test_import.py`, `tests/test_validation.py`, `tests/test_api.py` | `.github/workflows/ci.yml`, ruleset on `main`, `docker/api.Dockerfile` + `api` service |
| **D** | R analysis & recommendation | `r/analysis.R`, `r/plots.R`, `r/report.qmd`, `r/tests/` | R environment with `renv` (`r/renv.lock`) |

## How to read this guide

Everyone reads chapters 1–3 in week 1. After that, each person mainly follows their own role chapter.
Everyone does chapters 8–9 together.

1. [Install the tools](01-install-tools.md) – everyone, before the first team session
2. [Repository structure](02-repository-structure.md) – every file, what it is for, and who owns it
3. [Week 1: team setup and Git workflow](03-week-1-team-setup.md) – repo, board, 15 issues, ruleset, interface contract, skeleton, first CI, first PR
4. [Role A – Database & data access](04-role-a-database.md)
5. [Role B – Web application & UI](05-role-b-application.md)
6. [Role C – Import, validation, API & CI](06-role-c-import-logic-ci.md)
7. [Role D – R analysis & recommendation](07-role-d-r-analysis.md)
8. [Integration (weeks 4–5), park-management analysis, hand-in (week 6)](08-integration-analysis-handin.md)
9. [Common pitfalls and grading checklist](09-pitfalls-and-grading.md)

## Timeline at a glance (six lecture weeks; the Christmas break does not count)

| Week | Milestone | Everyone has… |
|---|---|---|
| 1 | **M1 Setup** | tools installed, roles and variant chosen, repo + board + 15 issues, ruleset, schema + contract in issue #1, skeleton, **CI green**, **first PR merged** |
| 2–3 | **M2 Parts** | their own part working against small test data, with tests. **Review with the lecturer at the end of week 3** |
| 4–5 | **M3 Integration** | everything running in Docker, R reading from the DB, extensions finished, park question answered |
| 6 | **M4 Hand-in** | a rehearsal with a new export, cross-review, README, AI logs, release `v1.0`, presentation PDF in `docs/` |

## The grade in one table (from the brief)

| Criterion | Assessed | Share |
|---|---|---|
| Functionality and scope of **your own** part | individual | 30 % |
| Code quality and tests | individual | 20 % |
| Analysis and recommendation | team | 15 % |
| Integration (parts work together, Docker, fresh setup) | team | 10 % |
| Way of working (issues, PRs, reviews, CI) | team + individual | 10 % |
| AI use, reflected and documented | individual | 5 % |
| Presentation and questions | individual | 10 % |

> **A clean, complete core with a well-founded recommendation beats many half-finished extensions.**
> In the demo you will import a **second export file you have never seen**, so your import must survive dirty data.

## A note about the code in this guide

The Python, SQL, HTML and R code in chapters 4–7 was copied out of this guide into a sample project and run.
Blocks marked *sketch* or *template* were not. That covers the schema, repository, validation, importer, services, REST API, web pages + templates,
their pytest tests, and the R functions, plots and testthat tests. They ran against PostgreSQL with synthetic data:
40 pytest tests and 15 testthat tests passed, coverage was 87 %, and ruff, Bandit and pip-audit were clean.
The Dockerfiles, `compose.yaml`, `ci.yml`, the Quarto template and blocks marked *sketch* follow the official
documentation but could not be executed while writing. Check them on your first run.
Use all snippets as starting points, **not** as finished solutions. You must understand and be able to explain every
line you hand in, and you must log your Copilot use (see chapter 3).
