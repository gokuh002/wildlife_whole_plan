# 8. Integration (weeks 4–5), park-management analysis, hand-in (week 6)

## 1. Integration – weeks 4–5 (milestone M3, issue #15)

**Goal:** everything runs with one command, R reads from the DB, extensions are finished, and the park question is
answered. From now on **`main` must always be demo-ready.**

### The complete `compose.yaml`

```yaml
name: wildlife

services:
  db:                                        # owner A
    image: postgres:17
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./db/00-create-test-db.sql:/docker-entrypoint-initdb.d/00-create-test-db.sql:ro
      - ./db/schema.sql:/docker-entrypoint-initdb.d/01-schema.sql:ro
      - ./db/seed.sql:/docker-entrypoint-initdb.d/02-seed.sql:ro
    ports:
      - "127.0.0.1:5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10

  api:                                       # owner C
    build:
      context: .
      dockerfile: docker/api.Dockerfile
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - ./data:/data:ro
    ports:
      - "127.0.0.1:8000:8000"
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]
      interval: 10s
      timeout: 5s
      retries: 5

  web:                                       # owner B
    build:
      context: .
      dockerfile: docker/web.Dockerfile
    environment:
      API_URL: http://api:8000
    depends_on:
      api:
        condition: service_healthy
    ports:
      - "127.0.0.1:8080:8080"

volumes:
  pgdata:
```

Brief rules and how this file meets them:

| Rule (brief) | How |
|---|---|
| One `compose.yaml` starts everything | `docker compose up --build` starts db, api, web |
| Passwords in `.env`, only `.env.example` in Git | `${POSTGRES_PASSWORD}` is read from `.env`, and `.env` is in `.gitignore` |
| Fixed image versions, never `latest` | `postgres:17`, `python:3.12-slim` |
| Ports bound to 127.0.0.1 | `"127.0.0.1:8080:8080"` etc. |
| Containers do not run as root | `USER appuser` in both Dockerfiles. The postgres server process runs as user `postgres` |
| Fresh start | `docker compose down -v` then `docker compose up --build` |

R/Quarto runs on the laptop (no Shiny container, because E7 is not chosen) and connects to `127.0.0.1:5432`.

### Integration routine (do this together, e.g. every lecture session in weeks 4–5)

1. Everyone: `git switch main && git pull`.
2. `docker compose down -v && docker compose up --build` (one laptop on the projector).
3. Walk through the **end-to-end scenario**:
   1. <http://localhost:8080> opens and the navigation works (B)
   2. import `data/detections_export.csv` → the report shows ~3–5 % rejected rows with line + reason → download the CSV (C, B)
   3. import the hiker counts (`docker compose exec api python -m app.cli import-hikers /data/hiker_counts.csv` or the import screen) (C)
   4. table view: filter by species "Wildkatze", page 2, edit one row, delete one row (B, A)
   5. try deleting a species that is in use → clear message (A, B)
   6. dialog 3 with count 0 → the message appears in the form (C, B)
   7. <http://localhost:8000/docs> shows all endpoints (C)
   8. `cd r && quarto render report.qmd` → the report shows the figures from the database (D)
4. Every problem → a new issue (label `bug`, assigned, linked to #15) → fixed via PR.

### Typical integration bugs (and who fixes them)

| Symptom | Likely cause | Fix |
|---|---|---|
| web shows "500 Internal Server Error" | API not reachable (`API_URL` wrong, api not healthy) | `docker compose logs api web` (B/C) |
| field is empty in the table | JSON name mismatch (`date` vs `observed_on`) | agree in #1, fix one side (B/C) |
| import rejects all rows | header or species names differ (spaces, case, BOM) | look at the first reasons (C) |
| R: "password authentication failed" | `.env` password differs from the one the volume was created with | `docker compose down -v` and start again (A/D) |
| schema change "has no effect" | init scripts only run on an empty volume | `docker compose down -v` (A) |
| `glm` error / odd numbers in R | `integer64` from `count(*)` | cast `::int` in SQL (D) |

### Extensions checklist (team of 4 needs ≥ 5, everyone owns ≥ 1)

| Ext. | Owner | Done when |
|---|---|---|
| E1 edit/delete/protect | A, B | edit form for observations (and species/locations); deleting used records shows A's message |
| E2 plausibility ranges | C | `species_range` filled. Implausible weight/size/age rejected with "expected a–b", and tested |
| E4 hiker counts | C | hiker CSV imported with defect report; "hikers per day" view/page; used in Q3 |
| E5 observer | A | `observer` table, "entered by" in dialog 3, imports use "Import" |
| E8 count model | D | Poisson/neg. binomial model with rate ratios + CI in the report, interpreted correctly |
| E9 web + REST API | B, C | `/docs` works; web app uses only the API |

**Feature freeze at the end of week 5.** Week 6 is for rehearsing, fixing and presenting. No new features.

---

## 2. Rehearse with an unseen file (end of week 5)

The demo includes "import a second export file you have never seen". Prepare like this:

1. Each person (not C!) secretly creates a **copy** of 100 rows from `detections_export.csv` and adds 5–10 new kinds
   of dirt: `27.01.2025` dates, `5,0` decimals, `rotfuchs` lowercase, trailing spaces, an empty line, a missing
   column value, `NaN`, a duplicate of an already imported row, a new unknown location, a row with an extra comma,
   a file saved with Excel (BOM / `;` separator).
2. C imports each file on a fresh DB. The import must **finish**, store valid rows, and give **understandable reasons**
   for every rejected row.
3. Every crash or misleading message → issue + test case in `tests/fixtures/` → fix.

Decide as a team (and write in the README) how you treat borderline cases: e.g. `rotfuchs` (reject vs normalise),
`5,0` (reject vs convert). Either is fine if it is **consistent, documented and tested**.

---

## 3. The park-management analysis

**The decision:** *Should the hiking trail at Waterhole North (Wasserloch Nord) be closed in spring?*
**Options:** (1) keep open, (2) close March–June, (3) close only at dawn and dusk, (4) reroute away from the
water, (5) guide visitors (signs, quota).
**The board wants:** *when, where and how strongly do hikers affect the animals?*

### Q1 – When are the animals active? (activity pattern: hour of day × species)

* Data: `v_detections_per_hour`. Plot: heatmap hour × species (`plot_activity`), for Wasserloch Nord and for all
  locations.
* Expect: deer, foxes and boar mostly at **dawn, dusk and night**, wildcat often nocturnal/crepuscular.
* Why it matters: if animals are hardly active when hikers are on the trail (daytime), a full closure may be
  unnecessary, and option 3 (dawn/dusk) may be enough. If animals come in daylight in spring, the overlap is real.
* Also show the **hiker profile** (hikers per hour of day) in the same layout, so the overlap is visible.

### Q2 – When is the waterhole busy? (detections per month at Wasserloch Nord, per species)

* Data: `v_observation_detail` filtered to Wasserloch Nord, grouped by month × species. Plot: lines or bars,
  `facet_wrap(~species)`, March–June shaded.
* Compare with **hikers per month** (E4, `v_hikers_per_day`). Is the busy season for animals the same as for
  hikers?
* Careful: more detections can mean more animals *or* the same animals visiting more often (camera traps count
  visits, not individuals).

### Q3 – Do hikers disturb the animals? (the statistical core, E8)

**The trap (explain this in the presentation, because it shows understanding):** hikers walk during the **day**, and
most animals are active at **night and twilight**. A naive correlation "hours with many hikers have few
detections" would appear **even if hikers had no effect at all**, simply because both follow the clock.
This is **confounding by time of day**. The brief says: *"take the time of day into account."*

**Approach, step by step:**

1. **Build the hourly grid** (`build_hourly_grid`): one row per day × hour at Wasserloch Nord, with
   `detections` (0 if none), `hikers` (from the counter at Wasserloch Nord), `spring` (March–June) and `daypart`
   (night/dawn/day/dusk). Including zero-hours is essential.
2. **Descriptive comparison first** (`plot_hikers_vs_detections`): mean detections per hour by hiker group
   (0, 1–10, 11–30, > 30), **separately for each daypart**, spring vs rest of year. Within the same daypart, do
   hours with more hikers have fewer detections? Is that stronger in spring? Always show how many hours each bar rests on.
3. **Count model (E8):** detections are counts (0, 1, 2, …) → **Poisson regression**:
   `detections ~ hikers10 * spring + daypart`.
   * `daypart` adjusts for time of day (the confounder).
   * `hikers10 * spring` estimates the hiker effect outside spring **and** how it changes in spring (interaction).
   * Check **overdispersion** (Pearson χ² / df > 1.5) → use a **negative binomial** model (`MASS::glm.nb`) instead.
   * Report **rate ratios** `exp(coefficient)` with **95 % confidence intervals**: "per 10 extra hikers in an hour,
     the expected number of detections changes by factor 0.80 (95 % CI 0.66–0.98)".
4. **Robustness checks** (pick 1–2, each takes little code):
   * **Delayed avoidance:** do days with many hikers have fewer detections in the *following* dusk/night? (Aggregate
     per day: `hikers_day` vs detections in the next night.) This tests "animals avoid the waterhole", which a
     same-hour model cannot see.
   * **Per species:** fit the model for each of the main species (wildcat may react differently from boar).
   * **Control location:** compare the spring change at Wasserloch Nord with a camera far from the trail (e.g.
     Waldrand Ost). If both change the same way in spring, it is the season, not the hikers.
   * Simple test alternative (if the model is too much): within dawn/dusk hours, compare detection rates of hours
     with 0 hikers vs > 0 hikers using a rate test (`poisson.test(c(x1, x2), c(hours1, hours2))`).
5. **Write down what the data can and cannot show** (next section).

**What correlation can show here, and what it cannot:**

| The data CAN show | The data CANNOT show |
|---|---|
| whether detections are lower in hours/days with more hikers, after adjusting for daypart and season | that hikers *cause* the decline (other factors such as weather, holidays or dogs move with hiker numbers) |
| whether that association is stronger in spring | effects on **breeding success** (we see visits, not cubs raised) |
| when animals and hikers overlap | **individual** animals: 10 detections may be 1 fox visiting 10 times |
| | what happens after a closure (no data from a closed year) |

Other limits to name: one year, one waterhole, one counter; camera detection range and malfunctions; estimated
age/weight are guesses from images; 3–5 % of rows were rejected (could they be systematic, e.g. one camera?);
counter errors; fixed daypart hours.

### Q4 – What do you recommend?

Choose **one** of the five options and justify it with your diagrams. Use this decision guide. Your result decides,
not your preference:

| What you found | Fitting option |
|---|---|
| No meaningful association in any daypart, spring or not (rate ratios ≈ 1, narrow CIs) | **1 keep open**, possibly with **5 guide visitors** and continued monitoring |
| Association mainly in **dawn/dusk** hours in spring, little overlap at midday | **3 close at dawn and dusk** (targeted, keeps most hiking) |
| Clear, strong association in spring across dayparts, plus delayed avoidance (fewer visits after busy days) | **2 close March–June**, or **4 reroute** if a route further from the water is feasible (protects habitat *and* keeps the trail) |
| Weak or uncertain evidence (CI includes 1, small numbers) | **5 guide visitors** (signs, quota, dogs on leash) + **monitoring with an evaluation plan**. Re-decide after the next season |

**How to word it, with uncertainty.** Template:

> **We recommend option 3: close the trail section at Wasserloch Nord at dawn and dusk (05–09 h and 18–22 h)
> from March to June.**
>
> **Evidence:** in spring, each additional 10 hikers in an hour went along with about 30 % fewer animal detections
> at the waterhole (rate ratio 0.68, 95 % CI 0.52–0.89), after accounting for time of day. Outside spring the
> association was weaker and not clearly different from zero. Animal activity peaks at dawn and dusk (Figure 1),
> exactly when early and late hikers pass (Figure 3).
>
> **Uncertainty:** this is one year of observational data from one waterhole. We see fewer *detections*, not
> proven harm to breeding, and other factors (weather, holidays, dogs) may play a role. The confidence interval
> is wide.
>
> **Why this option:** it addresses the hours with the strongest overlap while keeping the trail open for most
> hikers (≈ 80 % of hiker traffic is between 09 and 18 h), which supports acceptance.
>
> **Next step:** keep the cameras and counters running during the trial closure and compare 2026 with 2025.
> This turns the decision into an evaluation.

(The numbers above are placeholders. Use your own results and figure numbers.) Good wording uses
"is associated with", "is consistent with" and "we estimate", and avoids "proves" or "causes". Always give the size
of the effect *and* its interval, and connect each claim to a figure.

**Make the decision as a team** (D presents the analysis, then everyone discusses for 30 minutes). Everyone must be able
to explain the recommendation in the Q&A.

---

## 4. Week 6 – Hand-in (milestone M4)

### Fresh-DB demo script (rehearse it at least twice, timed)

```bash
git switch main && git pull
docker compose down -v                 # wipe everything, live in front of everyone
docker compose up --build -d           # fresh DB from schema.sql + seed.sql
docker compose ps                      # db healthy, api healthy, web running
# browser: http://localhost:8080 → Import → choose the UNSEEN file → report → download CSV
docker compose exec api python -m app.cli import-hikers /data/hiker_counts.csv
# browser: table view, filter, edit, delete-protection, dialog with an invalid value
# browser: http://localhost:8000/docs
cd r && quarto render report.qmd       # show the report with the recommendation
```

Backup plan: have the images pre-built (`docker compose build` the evening before), the unseen-file import tested
on a second laptop, and screenshots in the slides in case the projector laptop fails.

### README (the fresh start in at most 5 steps)

````markdown
# Wildlife camera traps – information system

Should the Albtrauf trail at Wasserloch Nord be closed in spring? Our system imports camera-trap exports,
stores them in PostgreSQL and answers the question with an R analysis. **Our recommendation: …** (see report).

## Quick start (fresh setup)
1. Install Docker Desktop, then `git clone https://github.com/OWNER/wildlife-camera-traps.git && cd wildlife-camera-traps`
2. Copy the settings: `cp .env.example .env` (Windows PowerShell: `Copy-Item .env.example .env`)
3. Start everything: `docker compose up --build`
4. Open http://localhost:8080 and import `data/detections_export.csv` (API docs: http://localhost:8000/docs)
5. Analysis: open `r/r.Rproj` in RStudio, run `renv::restore()`, then `quarto render report.qmd`

## Architecture and decisions
Variant 2 (web app) because … · diagram: docs/architecture.md · interface contract: docs/interface-contract.md

## Team and who did what
| Person | Role | Main issues / PRs | Extensions |
|---|---|---|---|
| … | A – Database | #2, #3, #4 | E1, E5 |
| … | B – Application | #5, #6, #7 | E1, E9 |
| … | C – Import, logic, CI | #8–#11 | E2, E4, E9 |
| … | D – R analysis | #12–#14 | E8 |

## Development
venv + `pip install -r requirements.txt -r requirements-dev.txt`, `pre-commit install`, `pytest`. CI: …
## AI use
See docs/ai-log-<name>.md for each team member.
````

### AI logs (each person, individual grade 5 %)

- [ ] `docs/ai-log-<name>.md` exists for **every** student
- [ ] ≥ 5 important prompts, each with the result and **what you checked or changed**
- [ ] ≥ 1 case where the **AI was wrong** and how you noticed (failing test, review, docs)
- [ ] 1 **Copilot review (Ask)** of another member's code, with what was useful and what was not
- [ ] "AI use" section filled in **every PR**
- [ ] no secrets, no real personal data in prompts

### Release v1.0 and submission

```bash
git switch main && git pull               # everything merged, CI green
git tag -a v1.0 -m "Hand-in version"
git push origin v1.0
gh release create v1.0 --title "v1.0 – hand-in" --notes "Final hand-in. See README for setup." docs/presentation.pdf
```

- [ ] tag `v1.0` on `main` (GitHub → Releases shows it)
- [ ] `docs/presentation.pdf` committed
- [ ] lecturer added as collaborator with **read** access
- [ ] README: variant decision, ≤ 5 setup steps, who did what
- [ ] all issues closed or explicitly moved to "future work"

### The 20-minute presentation (team of 4: 12 min slides + 8 min demo)

Every student presents **their own part** and answers questions about it.

| Time | Who | Content |
|---|---|---|
| 0:00–1:00 | D | The question, the five options, what we recommend (headline first) |
| 1:00–3:30 | A | ERM → tables, constraints that reject bad data, repository (parameterised SQL), in-use protection, DB in Docker |
| 3:30–6:00 | C | Import + validation rules (one example rule + its test), defect report, REST API, CI pipeline + ruleset |
| 6:00–8:00 | B | UI design, layering (web → API → services → repository), validation messages in forms, HTMX table |
| 8:00–12:00 | D | Q1–Q3 with 3–4 figures, the count model in plain words, **recommendation with uncertainty and limits** |
| 12:00–13:30 | A (demo) | `docker compose down -v` → `up --build`: fresh database |
| 13:30–15:30 | C (demo) | import the **unseen file** → defect report → CSV download |
| 15:30–18:00 | B (demo) | dialogs, table filter/paging, edit, delete-protection message, invalid input message |
| 18:00–19:30 | D (demo) | rendered report on the fresh data |
| 19:30–20:00 | all | buffer |

Slide tips: one message per slide, big figures, at most ~12 slides. Also prepare a "how we worked" slide (board,
PRs, reviews, CI, AI use), because "way of working" is graded too. Rehearse with a timer, twice.

**Q&A preparation:** each person writes down 5 questions the lecturer might ask about *their* code, and practises
answering without notes. For example: "Why is this a foreign key with RESTRICT?", "What happens if the same file is
imported twice?", "Why HTMX instead of plain forms?", "What does a rate ratio of 0.8 mean?", "Where did Copilot get
something wrong?"
