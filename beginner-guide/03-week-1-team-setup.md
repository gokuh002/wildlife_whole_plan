# 3. Week 1 – team setup, Git workflow, first CI, first PR (milestone M1)

**Goal of week 1:** roles and variant decided · repo, board and 15 issues exist · ruleset protects `main` ·
schema + interface contract agreed in issue #1 · skeleton runs on every laptop · **CI is green** ·
**the first PR is reviewed and merged**.

Suggested order (who does what):

| Step | Who | Result |
|---|---|---|
| 3.1 Kick-off meeting | All | roles, variant, extensions, team rules |
| 3.2 Create the repository | C (CI owner) | repo with README, collaborators invited |
| 3.3 Labels, milestones, board | C + B | labels `A`/`B`/`C`/`D`/`all`, milestones M1–M4, a Board project |
| 3.4 Create the 15 issues | C, **before any PR** | issues #1–#15, so the numbers match the brief |
| 3.5 Interface contract in issue #1 | All (A drafts the schema) | agreed signatures, schema, endpoints, R functions |
| 3.6 Skeleton PR | C (config + CI), A (db + compose), B (web stub), D (r stub) | one PR each, everything starts |
| 3.7 Ruleset on `main` | C | PR + 1 approval + green checks required |
| 3.8 First PR merged | Everyone reviews at least one | M1 done |

---

## 3.1 Kick-off meeting (60 min, everyone)

Decide and write down (later in the README):

1. **Roles A–D** (see [index](index.md)). Each person owns one part and one infrastructure building block.
2. **Variant:** web app (FastAPI REST + Jinja/HTMX pages), PostgreSQL 17 in Docker. Note one sentence of *why*.
3. **Extensions:** E1, E2, E4, E5, E8, E9. Everyone owns at least one.
4. **Team rules:** where you chat (e.g. a WhatsApp/Discord group), when you meet outside lectures, that you reply
   within 24 h, and that **nobody merges their own PR**. Reviews happen within 24 h.
5. Look at the data together: open `data/*.csv` in VS Code and note the exact headers for issue #1.

## 3.2 Create the repository (C, 10 min)

1. On github.com: **+** (top right) → **New repository**.
   * Owner: **C's personal account** (it must have GitHub Pro via Education, because rulesets on *private*
     repos need Pro/Team. A *public* repo also works with a free account).
   * Name: `wildlife-camera-traps`, **Private**, tick **Add a README**, add a `.gitignore` → template **Python**.
2. **Settings → Collaborators → Add people:** add A, B, D (role *Write*). Add the lecturer with **Read** access
   at the latest for hand-in. (On a personal repo every collaborator gets write. If you need a true read-only role, create a free
   GitHub **organization** for the team instead.)
3. **Settings → General → Pull Requests:** allow **squash merging** only and tick
   **Automatically delete head branches**.
4. Everyone accepts the invitation (e-mail or github.com/notifications).

## 3.3 Labels, milestones and the board (C + B, 15 min)

Run this once from any folder (needs `gh auth login`). Replace `OWNER`:

```bash
REPO=OWNER/wildlife-camera-traps
for l in A B C D all; do gh label create "$l" --repo $REPO --color 0e8a16 --force; done
gh label create extension --repo $REPO --color 5319e7 --force
gh api repos/$REPO/milestones -f title="M1 Setup"
gh api repos/$REPO/milestones -f title="M2 Parts"
gh api repos/$REPO/milestones -f title="M3 Integration"
gh api repos/$REPO/milestones -f title="M4 Hand-in"
```

> PowerShell users: run these lines in **Git Bash** (installed with Git), or create labels and milestones in the
> web UI: repo → **Issues → Labels / Milestones**. You can set due dates there too.

**Board (GitHub Projects):** repo → **Projects** tab → **New project** → template **Board** → name
"Wildlife board". Columns: **Todo · In progress · In review · Done**. In the project's **⋯ → Workflows** turn on:
*Auto-add to project* (filter `is:issue,pr`), *Item closed → Done*, *Pull request merged → Done*.
Rule: **move your card yourself** when you start (In progress) and when you open the PR (In review).

## 3.4 Create the 15 issues (C, **before anyone opens a PR**)

Issues and PRs share one number sequence. If someone opens a PR first, it becomes #1 and your numbers no longer
match the brief. So create all 15 issues **in this order** right away.

| # | Title | Label | Milestone | Assignee |
|---|---|---|---|---|
| 1 | Schema, interface contract, skeleton | all | M1 | all |
| 2 | schema.sql and seed data | A | M1→M2 | A |
| 3 | Repository layer | A | M2 | A |
| 4 | PostgreSQL in Docker | A | M1 | A |
| 5 | Main window, navigation | B | M2 | B |
| 6 | Dialogs 1–3 (species, location, observation) | B | M2 | B |
| 7 | Table view, import screen | B | M2–M3 | B |
| 8 | Validation rules | C | M2 | C |
| 9 | Import and defect report | C | M2 | C |
| 10 | Service layer and REST API | C | M2–M3 | C |
| 11 | CI pipeline, ruleset | C | M1 | C |
| 12 | R functions, statistics | D | M2 | D |
| 13 | Diagrams, park question | D | M3 | D |
| 14 | Quarto report, renv | D | M3 | D |
| 15 | Integration, review, release | all | M3–M4 | all |

Script (Git Bash/macOS). It creates the issues in this order with a short body. Edit the bodies later:

```bash
REPO=OWNER/wildlife-camera-traps
new() { gh issue create --repo $REPO --title "$1" --label "$2" --milestone "$3" \
        --body "Goal: $1. Acceptance criteria: see interface contract in #1 and the guide."; }
new "Schema, interface contract, skeleton"              all "M1 Setup"
new "schema.sql and seed data"                          A   "M1 Setup"
new "Repository layer"                                  A   "M2 Parts"
new "PostgreSQL in Docker"                              A   "M1 Setup"
new "Main window, navigation"                           B   "M2 Parts"
new "Dialogs 1-3 (species, location, observation)"      B   "M2 Parts"
new "Table view, import screen"                         B   "M2 Parts"
new "Validation rules"                                  C   "M2 Parts"
new "Import and defect report"                          C   "M2 Parts"
new "Service layer and REST API"                        C   "M2 Parts"
new "CI pipeline, ruleset"                              C   "M1 Setup"
new "R functions, statistics"                           D   "M2 Parts"
new "Diagrams, park question"                           D   "M3 Integration"
new "Quarto report, renv"                               D   "M3 Integration"
new "Integration, review, release"                      all "M3 Integration"
gh issue list --repo $REPO   # check: numbers 1..15 in the right order
```

Then each person assigns themselves (`gh issue edit 3 --add-assignee @me`, or in the web UI).
Create extra issues for extensions later (E1, E2, E4, E5, E8 with label `extension`). They get numbers 16+,
which is fine.

A good issue body has: **Goal**, **Acceptance criteria** (a checklist), **Out of scope**, **Depends on**.
Example for #8:

```markdown
**Goal:** validation rules as small, testable functions in app/validation.py.

**Acceptance criteria**
- [ ] validate_row(row, refs) -> list[str] as agreed in #1
- [ ] rules: missing fields, unknown species/location, wrong date/time, count < 1, weight/size <= 0, gender
- [ ] E2: plausibility ranges per species
- [ ] one parametrised pytest case per rule, all green in CI

**Depends on:** #1 (contract). Does NOT need the database (pure functions).
```

## 3.5 The interface contract (issue #1, everyone, the most important hour of the project)

The brief says: *"Agree on the interfaces first. The schema (A) and these signatures go into issue #1 and into
your prompts. Tests use their own small data, so nobody waits for anybody. Change an interface only after a
comment in the issue."*

Paste this into issue #1 (and copy it to `docs/interface-contract.md`), then adapt it together:

````markdown
# Interface contract (v1, agreed on <date> by A, B, C, D)

## Conventions
- English names, snake_case, type hints, short docstrings.
- Line numbers in import reports: header = line 1, first data row = line 2.
- Required CSV fields: species, location, date (YYYY-MM-DD), time (HH:MM:SS), count (integer >= 1).
  Optional: gender (Male/Female/Unknown or empty), est_age_years (>= 0), est_weight_kg (> 0),
  est_size_cm (> 0), image_file.
- Duplicate = same species + location + date + time (UNIQUE constraint uq_observation).
- Names are matched after trimming spaces; case must match the reference lists.
- Spring = March 1 to June 30 (matches option 2 "close March to June").
- Environment variables: POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB, DATABASE_URL, TEST_DATABASE_URL, API_URL.
- Ports (bound to 127.0.0.1): db 5432, api 8000, web 8080.

## Schema (A) – full SQL in db/schema.sql
species(species_id PK, common_name UNIQUE, latin_name UNIQUE)
species_range(species_id PK/FK, max_age_years, min/max_weight_kg, min/max_size_cm)      -- E2
location(location_id PK, short_title UNIQUE, description, latitude, longitude)
observer(observer_id PK, display_name UNIQUE)                                            -- E5
observation(observation_id PK, species_id FK, location_id FK, observed_on, observed_at,
            animal_count >= 1, gender, est_age_years, est_weight_kg > 0, est_size_cm > 0,
            image_file, import_run_id FK, entered_by FK, checked_by FK)
import_run(import_run_id PK, file_name, kind, started_at, finished_at, rows_imported, rows_rejected)
import_error(import_error_id PK, import_run_id FK, line_number, reason)
hiker_count(hiker_count_id PK, location_id FK, counted_on, hour_of_day 0-23, hikers >= 0) -- E4
Views: v_observation_detail, v_detections_per_hour, v_hikers_per_day

## Repository (A) – the only place with SQL
SpeciesRepository(conn).list_species() -> list[Species]
SpeciesRepository(conn).add_species(common_name, latin_name) -> int
SpeciesRepository(conn).update_species(species_id, common_name, latin_name) -> None
SpeciesRepository(conn).delete_species(species_id) -> None      # raises InUseError if referenced
LocationRepository(conn): list_locations / add_location / update_location / delete_location (same pattern)
ObservationRepository(conn).add_observation(obs: NewObservation) -> int   # raises DuplicateError, ConstraintError
ObservationRepository(conn).search(species=None, location=None, date_from=None, date_to=None,
                                   page=1, page_size=25) -> tuple[list[ObservationRow], int]
ObservationRepository(conn).update_observation(observation_id, obs) / delete_observation(observation_id)
ImportRunRepository(conn).start(file_name, kind) -> int / finish(run_id, imported, rejected) / errors(run_id)
HikerCountRepository(conn).add_count(location_id, counted_on, hour_of_day, hikers) -> int

## Validation and import (C)
validate_row(row: dict[str, str], refs: Refs) -> list[str]      # [] = valid; messages are user-facing English
import_detections(conn, file_name, text) -> ImportReport          # .import_run_id, .imported, .rejected[(line, reason)]
import_hiker_counts(conn, file_name, text) -> ImportReport        # E4

## REST API (C) – JSON, docs at http://localhost:8000/docs
GET  /species                  POST /species        PUT /species/{id}        DELETE /species/{id}
GET  /locations                POST /locations      PUT /locations/{id}      DELETE /locations/{id}
GET  /observations?species=&location=&from=&to=&page=&page_size=   -> {"items": [...], "total": n}
POST /observations             PUT /observations/{id}               DELETE /observations/{id}
POST /imports        (multipart file)  -> ImportReport
GET  /imports/{id}/errors.csv           -> CSV (line,reason)
POST /imports/hikers (multipart file)   -> ImportReport             # E4
GET  /hikers/daily?location=            -> [{"location", "counted_on", "hikers"}]   # E4
Errors: 422 {"detail": {"errors": ["..."]}}  (validation)   409 {"detail": {"errors": ["..."]}}  (in use / duplicate)

## R functions (D)
connect_db() -> DBIConnection
count_animals(con, species = NULL, location = NULL, period = NULL) -> integer   # period = c(from, to) dates
describe_species(con, species, location = NULL, period = NULL) -> tibble(variable, n, mean, median, sd)
plot_activity(con, location) -> ggplot
build_hourly_grid(con, location = "Wasserloch Nord") -> tibble(one row per hour of the year)
fit_disturbance_model(grid) -> glm                                                  # E8

## Change process
Propose a change as a comment here, wait for a thumbs-up from the affected owners, then update this text.
````

Every person pastes the relevant part of this contract into Copilot prompts (and it is referenced from
`.github/copilot-instructions.md`).

## 3.6 Everyone: get the project onto your laptop

```bash
git clone https://github.com/OWNER/wildlife-camera-traps.git
cd wildlife-camera-traps
code .
```

**Python environment** (after the skeleton PR has added `requirements*.txt`):

```powershell
# Windows (PowerShell)
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt -r requirements-dev.txt
pre-commit install
Copy-Item .env.example .env
```

```bash
# macOS
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt -r requirements-dev.txt
pre-commit install
cp .env.example .env
```

In VS Code: Ctrl/Cmd+Shift+P → **Python: Select Interpreter** → choose `.venv`. Your prompt now starts with
`(.venv)`. **Activate the venv every time you open a new terminal.**

Start the database and run the tests:

```bash
docker compose up -d db      # starts PostgreSQL in the background
docker compose ps            # "db" should be "healthy"
pytest                       # all tests green
```

## 3.7 The skeleton (one small PR per person, in week 1)

The skeleton is the *empty house*: every file exists, everything starts, CI is green, but almost nothing works yet.

### C: configuration files + first CI (branch `feature/11-ci-skeleton`)

**`.gitignore`** (extend GitHub's Python template with):

```gitignore
# secrets
.env
# python
.venv/
__pycache__/
.pytest_cache/
.ruff_cache/
.coverage
htmlcov/
# R / renv / Quarto
r/.Rproj.user/
r/.Rhistory
r/renv/library/
r/renv/staging/
r/report.html
r/report_files/
r/*_cache/
# OS / editors
.DS_Store
Thumbs.db
```

**`.gitattributes`**

```gitattributes
* text=auto eol=lf
*.bat text eol=crlf
*.ps1 text eol=crlf
*.png binary
*.jpg binary
*.pdf binary
```

**`pyproject.toml`**

```toml
[project]
name = "wildlife-camera-traps"
version = "0.1.0"
requires-python = ">=3.12"

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "S"]   # S = security rules (like Bandit)

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101"]                      # assert is how pytest works

[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["."]

[tool.coverage.run]
source = ["app", "web"]
```

**`requirements.txt`**: runtime. These versions were tested together for this guide. Pin with `==` so CI and
Docker install exactly what you tested:

```text
fastapi==0.165.2
uvicorn[standard]==0.56.0
jinja2==3.1.6
python-multipart==0.0.34
psycopg[binary]==3.3.10
httpx==0.29.0
python-dotenv==1.2.4
```

**`requirements-dev.txt`**

```text
pytest==9.2.0
pytest-cov==7.1.0
ruff==0.17.6
bandit==1.9.4
pip-audit==2.10.1
pre-commit==4.7.0
```

> If pip-audit later reports a vulnerability, raise the version of that package in a PR. Never ignore it silently.

**`.pre-commit-config.yaml`**

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
        args: ["--maxkb=2000"]
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.6
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks
```

Run `pre-commit autoupdate` once to bump the `rev:` values to the latest releases, then
`pre-commit run --all-files`. (If the gitleaks hook cannot install on a laptop, that person may skip it with
`SKIP=gitleaks git commit …`. CI still runs Gitleaks for everyone.)

**`.github/copilot-instructions.md`**, the development contract Copilot reads automatically:

```markdown
# Development contract for GitHub Copilot

Project: wildlife camera-trap information system (university team task). Variant: web app.
Stack: Python 3.12, FastAPI, Jinja2 + HTMX, psycopg 3, PostgreSQL 17 in Docker, pytest, ruff; R with DBI,
RPostgres, ggplot2, Quarto, testthat, renv.

## Architecture rules
- Layers: web (web/) -> REST API (app/api/) -> services (app/services.py) -> repository (app/repository.py) -> DB.
- SQL only in app/repository.py. Parameterised queries only (%s placeholders), never f-strings with SQL.
- Validation only in app/validation.py; the importer and the API both use validate_row().
- The web app never connects to the database; it calls the REST API through web/api_client.py.
- Follow the interface contract in docs/interface-contract.md exactly. Do not invent new signatures.

## Code style
- English names, snake_case, type hints, short docstrings, functions under ~30 lines.
- Every new function gets a pytest test (testthat in R). Tests use their own small data.
- No secrets in code; read configuration from environment variables.

## Never
- Never weaken, skip or delete tests, ruff rules, Bandit, pip-audit or Gitleaks to make CI pass. Fix the code.
- Never use `latest` Docker tags. Never run containers as root.
- Never put real personal data in code, data or prompts.
```

**`.github/pull_request_template.md`**

```markdown
## What and why
Closes #

## How to test
1.

## Checklist
- [ ] Tests added/updated, `pytest` green locally
- [ ] `ruff check .` and `ruff format --check .` clean
- [ ] Follows the interface contract (#1), or the contract change was agreed in #1

## AI use
- Tool/mode (Ask / Agent / Plan):
- What I asked (short):
- What I checked or changed myself:
```

**`tests/test_smoke.py`**, so CI has something to run on day 1:

```python
def test_smoke():
    assert 1 + 1 == 2
```

**First `.github/workflows/ci.yml`** (week 1 version; the full version is in [chapter 6](06-role-c-import-logic-ci.md#12-the-full-ci-pipeline-issue-11)):

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  python:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt -r requirements-dev.txt
      - run: ruff check .
      - run: ruff format --check .
      - run: pytest
```

### A: database skeleton (branch `feature/4-postgres-docker`)

`.env.example`, `compose.yaml` with only the `db` service, `db/00-create-test-db.sql`, a first `db/schema.sql`
with `species` and `location`. Full content in [chapter 4](04-role-a-database.md). Check:
`docker compose up -d db` then `docker compose exec db psql -U wildlife -d wildlife -c "\dt"` lists the tables.

### B: web skeleton (branch `feature/5-start-page`)

`web/__init__.py`, `web/main.py` with only the `/` route, `web/templates/base.html` + `index.html`,
`web/static/style.css`. Check: `uvicorn web.main:app --reload --port 8080` → <http://localhost:8080>.

### D: R skeleton (branch `feature/14-renv-setup`)

`r/r.Rproj`, `renv` initialised, `r/analysis.R` with one function and `r/tests/test-analysis.R` with one test.
See [chapter 7](07-role-d-r-analysis.md).

## 3.8 The Git workflow (everyone, every single change)

The golden rule: **never commit directly to `main`.** One branch per issue → PR → review by someone else →
merge → delete branch.

```text
main ──●─────────────────────●──────────── (protected)
        \                   / squash-merge after review + green CI
         ●──●──●  feature/9-import
```

### Step by step, with exact commands

```bash
# 0) start from an up-to-date main
git switch main
git pull

# 1) create a branch named after the issue:  feature/<issue-number>-<short-name>
git switch -c feature/9-import

# 2) work … then look at what changed
git status
git diff

# 3) stage and commit in small steps (one idea per commit)
git add app/importer.py tests/test_import.py
git commit -m "Add CSV importer with line numbers (#9)"
#   pre-commit runs ruff now. If it changed files, just "git add" them again and commit again.

# 4) push the branch to GitHub (first time with -u)
git push -u origin feature/9-import
#   later pushes on the same branch: just  git push

# 5) open a pull request
gh pr create --fill --base main
#   or click the yellow "Compare & pull request" button on github.com
#   In the description write "Closes #9" and fill in the "AI use" section.

# 6) wait for CI (green tick) and a review. Fix review comments with new commits + git push.

# 7) the REVIEWER (not you) clicks "Squash and merge". Afterwards, everyone:
git switch main
git pull
git branch -d feature/9-import
```

### Keeping your branch up to date with `main`

If GitHub says *"This branch is out-of-date"* or you need a teammate's merged code:

```bash
git switch feature/9-import
git pull origin main        # merges the latest main into your branch
# if there are conflicts: open the files, VS Code shows "Accept Current / Incoming / Both".
# Choose, save, then:
git add <the-files>
git commit                  # finishes the merge
git push
```

### Reviewing a PR (everyone, at least one review per week)

1. On github.com open the PR → **Files changed**. Read every file. Ask questions as comments on lines.
2. Try it locally: `gh pr checkout 12`, then `pytest`, and start the app.
3. Use Copilot **Ask** mode on the diff: *"Review this code for bugs, missing tests and violations of
   .github/copilot-instructions.md"* (this is the required Copilot review; note it in your AI log).
4. **Review changes → Approve** (or **Request changes** with clear reasons). Then **Squash and merge** if CI is green.

### Commit message style

`Verb in present tense + what + (#issue)`, e.g. `Add InUseError when deleting used species (#3)`.
Small commits are easier to review and show "who did what" in the grade.

## 3.9 Branch ruleset on `main` (C, after the first CI run)

Repo → **Settings → Rules → Rulesets → New ruleset → New branch ruleset**:

| Field | Value |
|---|---|
| Ruleset name | `protect-main` |
| Enforcement status | **Active** |
| Bypass list | *empty* (not even the owner) |
| Target branches | **Add target → Include default branch** |
| ✔ Restrict deletions | on |
| ✔ Block force pushes | on |
| ✔ Require a pull request before merging | Required approvals **1**, ✔ Dismiss stale approvals when new commits are pushed, ✔ Require conversation resolution |
| ✔ Require status checks to pass | ✔ Require branches to be up to date. **Add checks:** `python` (and later `gitleaks`, `docker`, `r`) |
| Allowed merge methods | Squash |

The status-check names appear in the search box only **after the workflow has run once** (that's why this step
comes after the first CI PR). Test it: try `git push` directly to `main`. It must be **rejected**.

> GitHub does not let you approve your own PR, so the "1 approval" rule forces a second person to review.
> "Nobody merges their own PR" is a team rule on top: the reviewer clicks merge.

## 3.10 Copilot and your AI log (start on day 1)

Required by the brief: Copilot use is marked and traceable.

| Copilot mode | Use it for |
|---|---|
| **Plan** | structure and split of work ("plan the files for issue #9 following the contract") |
| **Agent** | small steps, **test first**: "write a failing pytest for check_count, then make it pass" |
| **Ask** | understanding code ("explain this SQL"), reviews of others' PRs |

A good prompt always contains: the issue number, the relevant part of the interface contract, the file to change,
and what "done" means (tests). Example:

```text
Issue #8. Contract: validate_row(row: dict[str, str], refs: Refs) -> list[str], [] means valid.
Add a rule check_count to app/validation.py: count must be a whole number >= 1; message
"count must be at least 1, got <value>". First add parametrised pytest cases in
tests/test_validation.py for "0", "-2", "two", "" and "3", run them, then implement.
Do not change other rules.
```

Create `docs/ai-log-<yourname>.md` now and fill it as you go (not in week 6):

```markdown
# AI log – <Name> (role <A/B/C/D>)

| # | Date | Mode | Prompt (short) | Result | What I checked / changed |
|---|------|------|----------------|--------|--------------------------|
| 1 | 2026-.. | Agent | "Write pytest cases for check_count …" | 5 tests + function | Fixed message text, added "" case |

## A case where the AI was wrong
What it produced, how I noticed (failing test / review / docs), what I did instead.

## Copilot review of a teammate's code
PR #.., what Copilot (Ask) found, what was real and what was a false alarm.

## Reflection (5–10 sentences)
Where AI saved time, where it cost time, what I would do differently.
```

Rules: at least **5 important prompts**, at least **one AI mistake**, one **Copilot review of another member's code**,
**no secrets and no real personal data** in prompts, and **"The AI fixes the code – never the checks."**

## 3.11 Week 1 done? (milestone M1 checklist)

- [ ] Everyone ran the final check from chapter 1
- [ ] README: team, roles, variant decision + reasons, chosen extensions
- [ ] Issues #1–#15 exist with labels, milestones and assignees, plus a board with columns
- [ ] Issue #1 contains the agreed interface contract, and each owner has commented "agreed"
- [ ] `docker compose up -d db` works on all four laptops
- [ ] CI runs on PRs and is green
- [ ] Ruleset active: a direct push to `main` is rejected
- [ ] At least one PR per person is opened, and the first PR is reviewed by someone else and merged
- [ ] Everyone has `docs/ai-log-<name>.md` with the first entry
