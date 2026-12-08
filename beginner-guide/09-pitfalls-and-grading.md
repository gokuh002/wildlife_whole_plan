# 9. Common beginner pitfalls and the grading checklist

## Common pitfalls

### Git and GitHub

| Pitfall | Avoid it by |
|---|---|
| Working directly on `main` | always `git switch -c feature/<nr>-<name>` first. The ruleset blocks pushes to `main` anyway |
| Opening a PR before creating the 15 issues, so the numbers no longer match the brief | create issues #1–#15 first (chapter 3.4) |
| One giant PR at the end of week 3 | small PRs (< 300 lines), one per issue or sub-task. Reviewers can then actually review |
| Committing `.env`, `.venv/`, `renv/library/` or a 200 MB file | `.gitignore` from chapter 3, plus pre-commit `check-added-large-files`. If a secret was committed: **change the password**, because removing it from history is not enough |
| "It works on my laptop" | CI is the judge. Run `pytest` and `ruff check .` locally before pushing |
| Merge conflicts in the same file every day | own your files (chapter 2), pull `main` into your branch often (`git pull origin main`) |
| Approving PRs without reading them | review is graded ("way of working"). Leave at least one real comment or question |
| Forgetting "Closes #9" | the issue doesn't close and the board doesn't move. Use the PR template |
| Windows line endings breaking Docker/shell files | `.gitattributes` with `eol=lf` (chapter 3) |

### Python

| Pitfall | Avoid it by |
|---|---|
| Forgetting to activate the venv ("No module named fastapi") | prompt must show `(.venv)`. In VS Code select the `.venv` interpreter |
| SQL built with f-strings (`f"... WHERE name = '{name}'"`) | `%s` placeholders + parameter tuple, and SQL only in `repository.py` |
| Calling `commit()` inside repository methods | the request/test owns the transaction (`with psycopg.connect(...)`) |
| One bad row crashes the whole import | validate each row, catch `DuplicateError`/`ConstraintError` per row, and use savepoints (chapters 4, 6) |
| Line numbers off by one | header = line 1, so use `reader.line_num` |
| Validation duplicated in forms and importer, and slowly drifting apart | one `validate_row`, used by both (via the API) |
| Tests that need the real 4,000-row file or a running API | small fixtures + fakes (`FakeStore`, `FakeApi`). Tests must run in seconds |
| Tests that depend on each other's data | A's `conn` fixture rolls back after each test |
| Copilot "fixing" CI by deleting tests or adding `# noqa` everywhere | "The AI fixes the code – never the checks." Review every Copilot diff |
| Hard-coding species names in the UI | dropdowns from the database via the API |

### Docker

| Pitfall | Avoid it by |
|---|---|
| Docker Desktop not started ("cannot connect to the Docker daemon") | start it first and wait for "Engine running" |
| Changed `schema.sql`, nothing happens | init scripts only run on an empty volume: `docker compose down -v` |
| Password changed in `.env`, now "authentication failed" | the volume keeps the old password: `docker compose down -v` |
| Port 5432 already in use | a local PostgreSQL is running, so stop it, or map `"127.0.0.1:5433:5432"` and adjust `.env` URLs |
| Using `localhost` inside a container | containers reach each other by service name (`db`, `api`) |
| `image: postgres:latest` | fixed versions only (`postgres:17`) |
| Ports published as `"5432:5432"` | bind to `127.0.0.1` (brief rule) |
| Code changes not visible in the container | `docker compose up --build` rebuilds the images |

### R

| Pitfall | Avoid it by |
|---|---|
| Working directory confusion (`cannot open file 'analysis.R'`) | always open `r/r.Rproj`. Tests use `source("../analysis.R")` |
| Package installed but missing for teammates/CI | `renv::snapshot(type = "all")` + commit `renv.lock` |
| Exporting a CSV from the DB and analysing that | the brief requires reading via DBI directly |
| `integer64` columns break `glm` | cast `count(*)::int`, `sum(...)::int` in SQL |
| Joining only hours *with* detections to hiker counts | build the full hourly grid with zeros |
| Ignoring time of day in Q3 | include `daypart` in the model and compare within dayparts |
| "Hikers cause animals to leave" | say "is associated with", give the CI, list the limits |
| Numbers typed into the report text | inline R `` `r value` `` so the report is reproducible |

### Teamwork and planning

| Pitfall | Avoid it by |
|---|---|
| Waiting for teammates ("I can't start until the API exists") | the interface contract + fakes + own test data. That is exactly why issue #1 exists |
| Starting extensions before the core works | core first (it is required to pass). "A clean core beats many half-finished extensions" |
| Writing the AI log in week 6 from memory | log each important prompt the same day |
| First full integration in week 6 | integrate every week from week 4. Feature freeze at the end of week 5 |
| Only one person can run the demo | everyone rehearses the fresh-DB demo once on their own laptop |
| Not able to explain your own code | for every Copilot-generated function, explain it to a teammate before merging |

---

## Grading checklist (mapped to the assessment criteria in the brief)

Tick these off at the end of week 5 and again before hand-in.

### Functionality and scope of your own part – individual, 30 %

**Core (required to pass):**

- [ ] Dialogs 1–3 (species, location, observation) and table view, dropdowns from the DB (B)
- [ ] Database with keys and constraints from `schema.sql`, built from scratch (A)
- [ ] Import with **stored** defect report, also for the **unseen file** (C)
- [ ] Layered code, **≥ 15 tests**, CI green (all, C)
- [ ] Fresh setup in ≤ 5 steps / one Docker command (all)
- [ ] R statistics, diagrams, and the four questions answered (D)
- [ ] AI log for every person (all)

**Per role:**

- [ ] **A:** PK/FK/NOT NULL/CHECK/UNIQUE · seed data · repository is the only SQL, all parameterised · `InUseError` with a clear message · views for app and R · repository tests on real PostgreSQL in CI · E1 (with B) · E5
- [ ] **B:** start page + navigation · dialogs 1–3 · search, filter, paging, edit, delete · import screen with line + reason + CSV · validation messages in forms · consistent design · web Dockerfile · E1 (with A) · E9 (with C)
- [ ] **C:** valid rows stored, faulty rows with line + reason · rules: missing fields, unknown species/location, wrong date/time, count < 1, weight/size ≤ 0, duplicates · one validation module used by the forms · import runs + errors stored, CSV download · REST endpoints · ≥ 15 pytest tests with a faulty fixture · CI + ruleset · E2 · E4 · E9
- [ ] **D:** functions with species/location/period parameters · n, mean, median, sd of age, weight, size · animals per species, age groups, weight boxplot by species + gender · four questions incl. hiker join · DBI, no CSV copies · Quarto report · testthat · renv · E8

### Code quality and tests – individual, 20 %

- [ ] Readable names (English, snake_case), type hints, short docstrings, small functions
- [ ] Layers respected: web → API → services → repository. No SQL outside `repository.py`
- [ ] Every new function has a test (pytest / testthat). Tests use their own small data
- [ ] Coverage ≥ 60 % for logic and data access (`pytest --cov` in CI with `--cov-fail-under=60`)
- [ ] ruff lint + format clean via pre-commit. No blanket `noqa`. Exceptions line by line with a reason
- [ ] No secrets in code. Configuration via environment variables

### Analysis and recommendation – team, 15 %

- [ ] Q1 activity pattern (hour × species), Q2 monthly pattern at Wasserloch Nord per species
- [ ] Q3: hourly grid with zeros, joined with hiker counts, **time of day accounted for**, spring vs rest of year
- [ ] E8 count model with rate ratios + 95 % CI. Overdispersion checked
- [ ] Q4: **one** of the five options, justified with the diagrams
- [ ] Uncertainty and limits stated clearly ("correlation is not proof")
- [ ] Reproducible: fresh DB → import → `quarto render` gives the same figures

### Integration – team, 10 %

- [ ] `docker compose up --build` starts db, api, web. `down -v` + `up --build` works live
- [ ] Fixed image versions, ports on 127.0.0.1, non-root containers, `.env` not in Git
- [ ] R reads from the Docker database
- [ ] The unseen file imports without a crash, with understandable reasons
- [ ] README with ≤ 5 setup steps tested by someone who did not write it

### Way of working – team and individual, 10 %

- [ ] 15 issues + extension issues, assigned, on the board, with milestones
- [ ] One branch per issue (`feature/<nr>-<name>`). PRs with "Closes #…" and an "AI use" section
- [ ] Every PR reviewed by another member. **Nobody merged their own PR**
- [ ] CI green on every PR (ruff, pytest + coverage with PostgreSQL, Bandit, pip-audit, Gitleaks, Trivy)
- [ ] Ruleset on `main` active (PR + approval + status checks, no force push)
- [ ] Each person has commits, PRs and reviews spread over the six weeks (visible "who did what")
- [ ] Interface changes discussed in issue #1 before being made

### AI use – individual, 5 %

- [ ] Copilot used in Plan / Agent / Ask mode, and `.github/copilot-instructions.md` exists and is used
- [ ] `docs/ai-log-<name>.md`: ≥ 5 important prompts, result, what you checked or changed
- [ ] ≥ 1 documented case where the AI was wrong and how you noticed
- [ ] A Copilot (Ask) review of another member's code
- [ ] No real personal data, no secrets in prompts

### Presentation and questions – individual, 10 %

- [ ] 20 min: 12 min slides + 8 min demo (team of 4). Every student presents their own part
- [ ] Demo on a fresh database, including the import of an unseen file
- [ ] Recommendation to the park management with diagrams
- [ ] Each person can explain and defend **their own code** (your mark depends on what you can explain, not on who typed it)

### Hand-in (last lecture date)

- [ ] GitHub repository with the lecturer as collaborator (read access)
- [ ] Release tag `v1.0` on `main`
- [ ] Presentation as PDF in `docs/`
- [ ] "Who did what" visible in README, issues and pull requests
