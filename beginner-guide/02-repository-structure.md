# 2. Repository structure – every file, its purpose, and its owner

One GitHub repository holds everything. Repo name suggestion: `wildlife-camera-traps`.

Owner letters: **A** database · **B** application/UI · **C** import/logic/CI · **D** R analysis · **All** shared.
"Owner" means *the person who writes it and answers questions about it*. Others may still open PRs against it,
but the owner reviews them.

> The brief lists B's files as "`app/gui/` or `web/`, `app/main.py`". In our web variant B's code lives in
> `web/` (with `web/main.py`), and C's REST API lives in `app/api/main.py`. Put this mapping in the README.

## The tree

```text
wildlife-camera-traps/
├── README.md                         All  What it is, variant decision + reasons, ≤5-step setup, who did what
├── LICENSE                           All  Optional (MIT is fine for a course repo)
├── compose.yaml                      A/B/C  One file that starts db (A), api (C) and web (B)
├── .env.example                      A    Template for the secrets file; copy it to .env (never commit .env)
├── .gitignore                        C    Keeps .env, .venv, caches, renv library, rendered reports out of Git
├── .gitattributes                    C    Forces LF line endings so Docker/SQL files work on Windows too
├── .dockerignore                     C    Keeps .env, .git, .venv, r/, data/ out of the Docker images
├── pyproject.toml                    C    Project metadata + settings for ruff, pytest and coverage
├── requirements.txt                  C    Pinned runtime packages (FastAPI, psycopg, …), used by Docker and CI
├── requirements-dev.txt              C    Pinned dev tools (pytest, ruff, bandit, pip-audit, pre-commit)
├── .pre-commit-config.yaml           C    Runs ruff + gitleaks automatically before every commit
│
├── .github/
│   ├── copilot-instructions.md       All  "Development contract" that Copilot reads with every prompt
│   ├── pull_request_template.md      C    PR checklist incl. the required "AI use" section
│   ├── ISSUE_TEMPLATE/task.md        C    Template for new issues (goal, acceptance criteria)
│   └── workflows/
│       └── ci.yml                    C    CI: ruff, pytest + coverage with PostgreSQL, Bandit, pip-audit, Gitleaks, Trivy, R tests
│
├── db/
│   ├── 00-create-test-db.sql         A    Creates the extra database wildlife_test on first start (for local tests)
│   ├── schema.sql                    A    All tables, keys, constraints, indexes and views
│   └── seed.sql                      A    Reference data: species, locations, plausibility ranges, observers
│
├── app/                              Python package for core logic + REST API (runs in the "api" container)
│   ├── __init__.py                   A    Makes app/ a package (empty)
│   ├── db.py                         A    Reads DATABASE_URL, gives one connection per request (get_conn)
│   ├── models.py                     A    Dataclasses shared by all layers: Species, Location, NewObservation, ImportReport…
│   ├── repository.py                 A    Data access layer: the ONLY place with SQL; InUseError, DuplicateError
│   ├── validation.py                 C    Small rule functions + validate_row(row, refs) -> list[str]
│   ├── importer.py                   C    Reads the CSV, validates each row, stores valid rows, collects (line, reason)
│   ├── services.py                   C    Use cases: create/edit/delete with validation, run an import, error CSV
│   ├── cli.py                        C    Command line: e.g. import hiker_counts.csv inside the container (E4)
│   └── api/
│       ├── __init__.py               C    Empty
│       ├── main.py                   C    FastAPI app: /species, /locations, /observations, /imports, /health
│       └── schemas.py                C    Pydantic request/response models (appear in /docs)
│
├── web/                              Python package for the web pages (runs in the "web" container)
│   ├── __init__.py                   B    Empty
│   ├── main.py                       B    FastAPI app that renders Jinja2 pages and calls the REST API
│   ├── api_client.py                 B    Small httpx wrapper around the REST API (ApiClient, ApiError)
│   ├── ui_logic.py                   B    Pure helper functions (paging, formatting) that are easy to test
│   ├── templates/
│   │   ├── base.html                 B    Layout with navigation to all functions
│   │   ├── index.html                B    Start page
│   │   ├── species.html              B    Dialog 1 (create species) + species table
│   │   ├── locations.html            B    Dialog 2 (create location) + locations table
│   │   ├── observation_form.html     B    Dialog 3 (create/edit observation) with dropdowns from the DB
│   │   ├── observations.html         B    Table view with search, filter, paging, edit, delete
│   │   ├── import.html               B    Import screen: choose file, start import
│   │   ├── hikers.html               B    Hikers per day (E4 view)
│   │   └── partials/
│   │       ├── observation_rows.html B    Table rows only (HTMX swaps them on search/filter/paging)
│   │       └── import_report.html    B    Defect report (line + reason) + CSV download link
│   └── static/
│       ├── style.css                 B    Styling (or a small classless CSS such as Pico.css)
│       └── htmx.min.js               B    HTMX library, downloaded once (no CDN needed in the demo)
│
├── docker/
│   ├── api.Dockerfile                C    Image for the API (python:3.12-slim, non-root user)
│   └── web.Dockerfile                B    Image for the web pages (python:3.12-slim, non-root user)
│
├── tests/
│   ├── conftest.py                   A    Shared fixtures: fresh test DB from schema.sql + rolled-back connection
│   ├── test_repository.py            A    Repository tests against real PostgreSQL
│   ├── test_validation.py            C    One test per validation rule (parametrised)
│   ├── test_import.py                C    Importer tests with fixture files and a fake store
│   ├── test_api.py                   C    REST endpoint tests with FastAPI's TestClient
│   ├── test_ui_logic.py              B    Page helpers + web routes with a fake API client
│   └── fixtures/
│       ├── detections_small.csv      C    10 clean rows for happy-path tests
│       ├── detections_faulty.csv     C    One row per kind of error (the "dirt museum")
│       └── hiker_counts_small.csv    C    A few hourly hiker counts (E4 tests)
│
├── r/                                R project (opened in RStudio via r/r.Rproj)
│   ├── r.Rproj                       D    RStudio project file; sets the working directory to r/
│   ├── .Rprofile                     D    Created by renv; activates the project library
│   ├── renv.lock                     D    Exact R package versions (renv::snapshot())
│   ├── renv/activate.R               D    Created by renv (commit it; renv/library/ stays ignored)
│   ├── db.R                          D    connect_db(): DBI connection using the same .env variables
│   ├── analysis.R                    D    count_animals(), describe_species(), hourly grid + count model for Q3
│   ├── plots.R                       D    ggplot2 functions: per species, age groups, weight boxplot, activity, Q2/Q3 plots
│   ├── report.qmd                    D    Quarto report: statistics, 4 park questions, recommendation
│   └── tests/
│       ├── test-analysis.R           D    testthat tests for the pure calculation functions
│       └── test-plots.R              D    testthat tests that plots build with the expected layers
│
├── data/                             Original files from the lecturer, NEVER edited by hand
│   ├── detections_export.csv         All  ~4,000 detections, 3–5 % faulty rows
│   ├── hiker_counts.csv              All  Hourly hiker counts (Wasserloch Nord, Wanderweg Albtrauf)
│   ├── species.csv                   All  8 species (source for seed.sql)
│   └── locations.csv                 All  6 camera locations with coordinates (source for seed.sql)
│
└── docs/
    ├── architecture.md               All  One diagram of the layers + containers, and the decisions
    ├── interface-contract.md         All  Copy of the issue #1 contract (kept up to date)
    ├── ai-log-<name>.md              each Personal AI log, one per student (≥ 5 prompts, 1 AI mistake, 1 Copilot review)
    ├── presentation.pdf              All  Final slides (hand-in)
    └── img/                          D    Exported figures used in README/slides (optional)
```

Generated and **ignored** (never committed): `.env`, `.venv/`, `__pycache__/`, `.pytest_cache/`,
`.ruff_cache/`, `.coverage`, `htmlcov/`, `r/renv/library/`, `r/.Rproj.user/`, `r/report.html`, `r/report_files/`.

## How the parts talk to each other

```text
 Browser ──► web (B, port 8080) ──HTTP/JSON──► api (C, port 8000) ──► services (C)
                                                                         │  uses validation (C)
                                                                         ▼
                                                                    repository (A) ──SQL──► db PostgreSQL (A, port 5432)
                                                                                                   ▲
 RStudio / Quarto (D) ──────────── DBI + RPostgres (read-only queries on views) ──────────────────┘
```

* **Layers:** user interface (web) → logic (services, validation, importer) → data access (repository) → database.
  The web app never contains SQL. It does not even connect to the DB.
* **Same rules everywhere:** the forms in `web/` send data to the API, and the API runs the *same* `validate_row`
  that the importer uses. Error messages travel back as `{"detail": {"errors": [...]}}` and are shown in the form.
* **R reads directly from the database** with DBI. There are no hand-made CSV copies.

## The data files (what is in them)

`detections_export.csv` header (from the brief):

```text
species,location,date,time,count,gender,est_age_years,est_weight_kg,est_size_cm,image_file
Rotfuchs,Wanderweg Albtrauf,2025-01-27,22:15:54,1,Female,3.1,5.0,36,WA_20250127_221554.jpg
Wildkatze,Waldrand Ost,2025-05-29,18:42:08,2,Male,2.9,-1.0,34,WR_20250529_184208.jpg   ← faulty: weight −1.0
```

* Species and location names are **German** (Rotfuchs = red fox, Wildkatze = wildcat, Reh = roe deer,
  Wildschwein = wild boar). Waterhole North = **Wasserloch Nord**.
* Open `hiker_counts.csv`, `species.csv` and `locations.csv` in VS Code (not Excel, which may change them) and
  write their exact headers into issue #1. This guide assumes hiker counts have *location, date, hour, count*
  columns. **Adapt the names to the real header.**
