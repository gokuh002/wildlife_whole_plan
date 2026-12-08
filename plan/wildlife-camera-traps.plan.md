---
name: Wildlife camera traps team project
overview: Six-week plan for the evaluated team task (Information Systems Development, WS 26/27). Build a Python + PostgreSQL + R information system for camera-trap data and answer "Should the hiking trail at Waterhole North be closed in spring?". Recommended variant is the web app (FastAPI + Jinja/HTMX, PostgreSQL in Docker, R/Quarto or Shiny).
todos:
  - id: w1-setup
    content: "Week 1 (all): roles, variant decision in README, repo + board + 15 issues, branch ruleset, copilot-instructions.md, schema + interface contract in issue #1, skeleton, first CI green, first PR merged"
    status: pending
  - id: a-schema
    content: "A: db/schema.sql (species, location, observation, import_run, import_error, hiker_count, observer) with PK/FK/NOT NULL/CHECK/UNIQUE + db/seed.sql from species.csv and locations.csv"
    status: pending
  - id: a-docker
    content: "A: postgres:17 service in compose.yaml with volume, schema at first start, .env.example, port 127.0.0.1, fixed version"
    status: pending
  - id: a-repository
    content: "A: app/repository.py repository classes, parameterised SQL only, InUseError on delete, views (detections per hour/location/month), tests/test_repository.py against real PostgreSQL in CI"
    status: pending
  - id: b-ui
    content: "B: start page + navigation, dialogs 1-3 with DB dropdowns, table view with search/filter/paging/edit/delete, import screen with defect report, validation messages in forms, web Dockerfile, tests/test_ui_logic.py"
    status: pending
  - id: c-validation-import
    content: "C: app/validation.py small rule functions, app/importer.py with import_run/import_error storage and CSV report download, >=15 pytest tests with faulty fixture file"
    status: pending
  - id: c-api-ci
    content: "C: FastAPI endpoints (species, locations, observations, imports) with /docs; .github/workflows/ci.yml with ruff, pytest+coverage, Postgres service, Bandit, pip-audit, Gitleaks, Trivy; ruleset on main"
    status: pending
  - id: d-r-analysis
    content: "D: renv project, r/analysis.R (count_animals, describe_species), r/plots.R (ggplot2 per species, age groups, weight boxplot by species and gender, activity), DBI/RPostgres from the DB, testthat tests"
    status: pending
  - id: d-park-question
    content: "D + team: four park questions incl. join with hiker_counts, spring vs rest of year by time of day, count model (E8), recommendation with uncertainty in r/report.qmd or Shiny"
    status: pending
  - id: w4-5-integration
    content: "Weeks 4-5 (all): everything in one compose.yaml, R reads from DB, extensions finished, park question answered"
    status: pending
  - id: w6-handin
    content: "Week 6 (all): rehearse with a new unseen export, docker compose down -v / up --build demo, cross-review, README, AI logs, release v1.0, presentation PDF in docs/"
    status: pending
---

# Wildlife camera traps: plan

See chat summary for the full per-person explanation. Key decisions:

- Variant: web app (FastAPI REST API + Jinja/HTMX templates), PostgreSQL 17 in Docker, R via DBI/RPostgres.
- Extensions (need at least 5, everyone owns one): E1 edit/delete/protect (A, B), E5 observer entity (A), E2 plausibility ranges (C), E4 hiker counts (C), E8 count model for question 3 (D), E9 web variant (B, C). Optional: E7 Shiny (D), E3 thumbnails / E6 map (B).
