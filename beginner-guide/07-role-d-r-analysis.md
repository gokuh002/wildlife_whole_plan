# 7. Role D – R analysis & recommendation

**You own:** `r/db.R`, `r/analysis.R`, `r/plots.R`, `r/report.qmd`, `r/tests/`. **Building block:** the R
environment with **renv** (`r/renv.lock`). **Issues:** #12 R functions + statistics, #13 diagrams + park question,
#14 Quarto report + renv. **Extension:** E8 (test or count model for question 3).
**Lecture links:** R (01, 02), Copilot tutorial 6 (ggplot2).

What the brief requires from you:

* functions **with parameters (species, location, period)**: number of animals; mean, median and standard
  deviation of age, weight and size
* **ggplot2:** animals per species, age groups of a species, boxplot of weight by species and gender
* the **four questions of the park management**, including the join with the hiker counts
* read **directly from the database with DBI**, with no hand-made CSV copies
* results as a **reproducible Quarto report**
* **testthat** tests for your most important functions

The whole team owns the *recommendation* (15 % team grade), but you lead it. The reasoning is in
[chapter 8](08-integration-analysis-handin.md#3-the-park-management-analysis).

---

## Week 1 – R project with renv (issue #14)

1. In RStudio: **File → New Project → Existing Directory** → choose the `r/` folder of the repo. This creates
   `r/r.Rproj`, and RStudio now always starts in `r/`.
2. In the RStudio **Console**:

```r
install.packages("renv")      # once per laptop, if not done in chapter 1
renv::init()                  # creates renv/, .Rprofile and renv.lock for this project
renv::install(c("DBI", "RPostgres", "dplyr", "tidyr", "tibble", "ggplot2", "MASS",
                "testthat", "knitr", "rmarkdown"))
renv::snapshot(type = "all")  # writes the exact versions into renv.lock
```

3. Commit `r/r.Rproj`, `r/.Rprofile`, `r/renv.lock`, `r/renv/activate.R`, `r/renv/settings.json`.
   **Never commit** `r/renv/library/` (it is in `.gitignore`).
4. Teammates (and CI) get exactly your versions by opening `r/r.Rproj` and running `renv::restore()`.

**Rule:** after installing any new package run `renv::snapshot(type = "all")` and commit `renv.lock` in the same PR.

Week-1 skeleton: `analysis.R` with `summarise_counts()` and `tests/test-analysis.R` with one test. Run the tests in
the Console (working directory `r/`):

```r
testthat::test_dir("tests")
```

## Week 2 – Connect to the database, first functions (issue #12)

### `r/db.R` – the same `.env` as Docker

```r
# Database connection for the analysis. Uses the same variables as Docker (.env in the repo root).
connect_db <- function(env_file = NULL) {
  candidates <- c(env_file, "../.env", "../../.env")  # from r/ or from r/tests/
  found <- candidates[file.exists(candidates)]
  if (length(found) > 0) readRenviron(found[1])
  DBI::dbConnect(
    RPostgres::Postgres(),
    host     = Sys.getenv("PGHOST", "localhost"),
    port     = as.integer(Sys.getenv("PGPORT", "5432")),
    dbname   = Sys.getenv("POSTGRES_DB"),
    user     = Sys.getenv("POSTGRES_USER"),
    password = Sys.getenv("POSTGRES_PASSWORD")
  )
}
```

The password stays in `.env` (not in Git, not in your R code). Try it:

```r
source("db.R")
con <- connect_db()           # needs: docker compose up -d db
DBI::dbListTables(con)
DBI::dbGetQuery(con, "SELECT count(*)::int AS n FROM observation")
DBI::dbDisconnect(con)
```

**Data for week 2:** the database is still empty until C's importer works (week 3). Meanwhile you can explore
`data/detections_export.csv` with `read.csv()` *to understand the data*, and test your functions with small
hand-made tibbles. The **final** code must read from the database.

### `r/analysis.R` – loading separated from calculating (tested)

The design that makes testing easy: **`load_*` functions talk to the database**, and **pure functions calculate**
from a data frame. Tests cover the pure functions with tiny tibbles and need no database.

```r
library(dplyr)

# ---- Loading (SQL lives here; always with parameters) -----------------------

load_observations <- function(con, species = NULL, location = NULL, period = NULL) {
  sql <- "
    SELECT species, location, observed_on, hour_of_day, month, animal_count, gender,
           est_age_years, est_weight_kg, est_size_cm
    FROM v_observation_detail
    WHERE ($1::text IS NULL OR species = $1)
      AND ($2::text IS NULL OR location = $2)
      AND ($3::date IS NULL OR observed_on >= $3::date)
      AND ($4::date IS NULL OR observed_on <= $4::date)"
  params <- list(
    if (is.null(species)) NA_character_ else species,
    if (is.null(location)) NA_character_ else location,
    if (is.null(period)) NA_character_ else as.character(period[1]),
    if (is.null(period)) NA_character_ else as.character(period[2])
  )
  tibble::as_tibble(DBI::dbGetQuery(con, sql, params = params))
}

# ---- Pure calculations (no database, easy to test) --------------------------

summarise_counts <- function(obs) {
  as.integer(sum(obs$animal_count))
}

describe_values <- function(obs, variables = c("est_age_years", "est_weight_kg", "est_size_cm")) {
  bind_rows(lapply(variables, function(v) {
    x <- obs[[v]][!is.na(obs[[v]])]
    tibble(variable = v, n = length(x), mean = mean(x), median = median(x), sd = sd(x))
  }))
}

# ---- Contract functions (issue #1) ------------------------------------------

count_animals <- function(con, species = NULL, location = NULL, period = NULL) {
  summarise_counts(load_observations(con, species, location, period))
}

describe_species <- function(con, species, location = NULL, period = NULL) {
  describe_values(load_observations(con, species, location, period))
}
```

Usage:

```r
count_animals(con)                                                  # all animals
count_animals(con, species = "Reh", period = c("2025-03-01", "2025-06-30"))
describe_species(con, "Wildschwein", location = "Wasserloch Nord")  # n, mean, median, sd
```

> **Parameters, not pasted strings:** `$1`, `$2` … plus `params = list(...)` is the R version of A's `%s`.
> Never build SQL with `paste0()` and user values.
>
> **`integer64` trap:** PostgreSQL `count(*)` and `sum()` return `bigint`, which RPostgres gives you as
> `integer64`. Some R functions (e.g. `glm`) misbehave with it. Cast in SQL: `count(*)::int`.

**Counting animals vs detections:** a *detection* is one row (one photo event), and *animals* is the sum of
`animal_count`. Say which one each diagram shows.

## Week 3 – Diagrams (issue #13)

### `r/plots.R` (tested)

Each plot function takes data (or `con`) and **returns** a ggplot object. It does not print or save, so it can be
tested and reused in the report and the slides.

```r
library(ggplot2)

plot_animals_per_species <- function(obs) {
  totals <- obs |> dplyr::count(species, wt = animal_count, name = "animals")
  ggplot(totals, aes(x = reorder(species, animals), y = animals)) +
    geom_col(fill = "darkgreen") +
    coord_flip() +
    labs(x = NULL, y = "Number of animals", title = "Animals per species")
}

plot_age_groups <- function(obs, species_name) {
  data <- obs |>
    dplyr::filter(species == species_name, !is.na(est_age_years)) |>
    dplyr::mutate(age_group = cut(est_age_years, breaks = c(0, 1, 3, 6, Inf),
                                  labels = c("< 1", "1-3", "3-6", "6+"), right = FALSE))
  ggplot(data, aes(x = age_group)) +
    geom_bar(fill = "steelblue") +
    labs(x = "Estimated age (years)", y = "Detections", title = paste("Age groups:", species_name))
}

plot_weight_boxplot <- function(obs) {
  data <- dplyr::filter(obs, !is.na(est_weight_kg), !is.na(gender))
  ggplot(data, aes(x = species, y = est_weight_kg, fill = gender)) +
    geom_boxplot() +
    labs(x = NULL, y = "Estimated weight (kg)", fill = "Gender",
         title = "Weight by species and gender")
}

plot_activity <- function(con, location) {
  data <- DBI::dbGetQuery(con, "
    SELECT species, hour_of_day, detections::int AS detections
    FROM v_detections_per_hour WHERE location = $1", params = list(location))
  ggplot(data, aes(x = hour_of_day, y = species, fill = detections)) +
    geom_tile() +
    scale_x_continuous(breaks = seq(0, 23, 3)) +
    scale_fill_viridis_c() +
    labs(x = "Hour of day", y = NULL, fill = "Detections",
         title = paste("Activity pattern at", location))
}
```

Diagram tips: one message per chart, a title that states it, axis labels with units, the same colours for the same
species everywhere, and no 3-D or pie charts. Save figures for the slides with
`ggsave("../docs/img/activity.png", p, width = 8, height = 5, dpi = 150)`.

### End of week 3: lecturer review

Show: `renv.lock`, the connection from R to the Docker DB, `count_animals`/`describe_species` with parameters, the
three required diagrams on real imported data, and green testthat tests.

## Weeks 4–5 – The four park questions + count model (issues #13, #14, E8)

The reasoning (what to compare and why) is in [chapter 8](08-integration-analysis-handin.md#3-the-park-management-analysis).
Here is the code.

### The hourly grid – the most important data step for question 3

To ask "are there fewer detections when there are more hikers?" you need **one row per hour of the year**,
*including the hours with zero detections*. If you only join detections to hikers, every row has ≥ 1 detection,
and you cannot see avoidance at all.

```r
daypart <- function(hour) {
  case_when(
    hour %in% 5:8   ~ "dawn",
    hour %in% 9:17  ~ "day",
    hour %in% 18:21 ~ "dusk",
    TRUE            ~ "night"
  )
}

# One row per day and hour, including hours WITHOUT detections (zeros matter!).
make_hourly_grid <- function(detections, hikers) {
  days <- seq(min(hikers$day), max(hikers$day), by = "day")
  tidyr::expand_grid(day = days, hour = 0:23) |>
    left_join(detections, by = c("day", "hour")) |>
    left_join(hikers, by = c("day", "hour")) |>
    mutate(
      detections = coalesce(detections, 0L),
      spring     = as.integer(format(day, "%m")) %in% 3:6,
      daypart    = factor(daypart(hour), levels = c("night", "dawn", "day", "dusk"))
    )
}

build_hourly_grid <- function(con, location = "Wasserloch Nord") {
  detections <- DBI::dbGetQuery(con, "
    SELECT observed_on AS day, hour_of_day AS hour, count(*)::int AS detections
    FROM v_observation_detail WHERE location = $1 GROUP BY 1, 2",
    params = list(location))
  hikers <- DBI::dbGetQuery(con, "
    SELECT h.counted_on AS day, h.hour_of_day::int AS hour, h.hikers
    FROM hiker_count h JOIN location l USING (location_id)
    WHERE l.short_title = $1",
    params = list(location))
  make_hourly_grid(detections, hikers)
}
```

The fixed daypart hours are a simplification (sunrise moves by about 3 hours over the year). If you have time,
compute dawn/dusk from real sunrise/sunset times (package `suncalc`) and mention it as an improvement.
Hours where the counter has no value stay `NA`. They are *missing*, not zero, and are left out of the model.

### E8 – count model (Poisson / negative binomial regression)

```r
# E8: count model. Poisson first; switch to negative binomial if overdispersed.
fit_disturbance_model <- function(grid) {
  data <- grid |>
    filter(!is.na(hikers)) |>
    mutate(hikers10 = hikers / 10)
  formula <- detections ~ hikers10 * spring + daypart
  model <- glm(formula, family = poisson, data = data)
  dispersion <- sum(residuals(model, type = "pearson")^2) / df.residual(model)
  if (dispersion > 1.5) model <- MASS::glm.nb(formula, data = data)
  model
}

rate_ratios <- function(model) {
  ci <- confint.default(model)  # Wald 95 % intervals
  tibble(
    term       = names(coef(model)),
    rate_ratio = exp(coef(model)),
    lower      = exp(ci[, 1]),
    upper      = exp(ci[, 2])
  )
}
```

How to read the output (example from a test run on **simulated** data, *not* your result):

| term | rate_ratio | lower | upper | meaning |
|---|---|---|---|---|
| hikers10 | 0.85 | 0.71 | 1.00 | outside spring: per 10 extra hikers in an hour, about 15 % fewer detections (CI touches 1 → weak evidence) |
| springTRUE | 1.32 | 1.15 | 1.51 | in spring, 32 % more detections at the same hiker level and daypart |
| hikers10:springTRUE | 0.80 | 0.66 | 0.98 | **in spring the hiker effect is stronger**: multiply by a further 0.80 per 10 hikers |
| daypartdawn / dusk | ≈ 1.6–1.7 | | | animals are most active at dawn and dusk (compared with night) |

The spring effect per 10 hikers is `0.85 × 0.80 ≈ 0.68`. To get its confidence interval, refit with
`spring` reversed (`relevel`), or use `car::deltaMethod`. Exact numbers come from *your* data.

### A plot for question 3

```r
plot_hikers_vs_detections <- function(grid) {
  summary <- grid |>
    dplyr::filter(!is.na(hikers)) |>
    dplyr::mutate(
      hikers_group = cut(hikers, breaks = c(-Inf, 0, 10, 30, Inf),
                         labels = c("0", "1-10", "11-30", "> 30")),
      season = ifelse(spring, "Spring (Mar-Jun)", "Rest of year")
    ) |>
    dplyr::group_by(daypart, season, hikers_group) |>
    dplyr::summarise(rate = mean(detections), hours = dplyr::n(), .groups = "drop")
  ggplot(summary, aes(x = hikers_group, y = rate, fill = season)) +
    geom_col(position = "dodge") +
    facet_wrap(~daypart) +
    labs(x = "Hikers in the same hour", y = "Detections per hour",
         fill = NULL, title = "Detections at Wasserloch Nord by hiker traffic")
}
```

Some bars rest on very few hours (e.g. "> 30 hikers at dawn"). Show the number of hours (`hours`) as a label
(`geom_text(aes(label = hours))`) or drop groups with fewer than ~20 hours. Otherwise you are interpreting noise.

### Question 1 and 2 helpers (write these yourself, same pattern)

* Q1 activity: `plot_activity(con, location)` above, for all locations and for Wasserloch Nord.
* Q2 busy months: `SELECT species, month, count(*)::int AS detections FROM v_observation_detail WHERE location = $1 GROUP BY 1, 2`,
  then `geom_line()` or `geom_col()` with `facet_wrap(~species)`, and the spring months highlighted
  (`annotate("rect", xmin = 2.5, xmax = 6.5, ...)`).

## Tests – `r/tests/` (tested)

`r/tests/test-analysis.R`:

```r
source("../analysis.R")

obs <- tibble::tibble(
  species = c("Reh", "Reh", "Reh"),
  animal_count = c(1L, 2L, 3L),
  est_age_years = c(2, 4, NA),
  est_weight_kg = c(20, 24, 22),
  est_size_cm = c(70, 72, 74)
)

test_that("summarise_counts adds up animal_count", {
  expect_equal(summarise_counts(obs), 6L)
})

test_that("describe_values ignores missing values", {
  result <- describe_values(obs)
  age <- result[result$variable == "est_age_years", ]
  expect_equal(age$n, 2)
  expect_equal(age$mean, 3)
  expect_equal(age$median, 3)
})

test_that("daypart puts hours into the right groups", {
  expect_equal(daypart(c(6, 12, 19, 2)), c("dawn", "day", "dusk", "night"))
})

test_that("hourly grid contains hours without detections as zero", {
  hikers <- tibble::tibble(day = as.Date(c("2025-04-01", "2025-04-02")), hour = 12L, hikers = c(5L, 0L))
  detections <- tibble::tibble(day = as.Date("2025-04-01"), hour = 6L, detections = 2L)
  grid <- make_hourly_grid(detections, hikers)
  expect_equal(nrow(grid), 48)
  expect_equal(sum(grid$detections), 2)
  expect_true(all(grid$spring))
})

test_that("model finds a negative hiker effect in simulated data", {
  set.seed(42)
  grid <- tibble::tibble(
    hikers = rpois(2000, 15), spring = rep(c(TRUE, FALSE), 1000),
    daypart = factor(sample(c("night", "dawn", "day", "dusk"), 2000, replace = TRUE))
  )
  grid$detections <- rpois(2000, exp(0 - 0.05 * grid$hikers))
  rr <- rate_ratios(fit_disturbance_model(grid))
  expect_lt(rr$rate_ratio[rr$term == "hikers10"], 1)
})

test_that("count_animals reads from the database", {
  skip_if(Sys.getenv("TEST_DATABASE_URL") == "", "no test database")
  source("../db.R")
  con <- connect_db()
  on.exit(DBI::dbDisconnect(con))
  expect_type(count_animals(con, species = "Reh"), "integer")
})
```

`r/tests/test-plots.R`:

```r
source("../plots.R")

obs <- tibble::tibble(
  species = c("Reh", "Reh", "Rotfuchs", "Rotfuchs"),
  gender = c("Male", "Female", "Male", "Female"),
  animal_count = c(1L, 2L, 1L, 1L),
  est_age_years = c(0.5, 4, 2, 7),
  est_weight_kg = c(20, 24, 6, 5)
)

test_that("weight plot is a boxplot by species and gender", {
  p <- plot_weight_boxplot(obs)
  expect_true(inherits(p, "ggplot"))
  expect_true(inherits(p$layers[[1]]$geom, "GeomBoxplot"))
})

test_that("animals per species sums animal_count", {
  p <- plot_animals_per_species(obs)
  expect_equal(sort(p$data$animals), c(2, 3))
})

test_that("age groups plot only uses the chosen species", {
  p <- plot_age_groups(obs, "Reh")
  expect_equal(unique(p$data$species), "Reh")
  expect_equal(as.character(p$data$age_group), c("< 1", "3-6"))
})
```

Run from `r/`: `testthat::test_dir("tests")`. `test_dir` runs each file *inside* `tests/`, which is why the files
use `source("../analysis.R")`. The database test is skipped unless `TEST_DATABASE_URL` is set, so CI stays simple.

**What to test (D):** counts and descriptive statistics on tiny known data (compute the expected values by hand) ·
NA handling · daypart boundaries (4/5, 8/9, 17/18, 21/22) · grid has 24 rows per day and zeros for empty hours ·
model recovers a known effect from simulated data · plots have the right geom and only the filtered data.

## The Quarto report – `r/report.qmd` (template)

````markdown
---
title: "Should the Albtrauf trail at Wasserloch Nord be closed in spring?"
subtitle: "Camera-trap analysis for the park management"
author: "Team <name> – A, B, C, D"
date: today
format:
  html:
    toc: true
    embed-resources: true
execute:
  echo: false
  warning: false
  message: false
---

```{r setup}
source("db.R")
source("analysis.R")
source("plots.R")
con <- connect_db()
obs <- load_observations(con)
grid <- build_hourly_grid(con)
```

## Data basis

The database contains `r nrow(obs)` detections (`r summarise_counts(obs)` animals) from
`r length(unique(obs$location))` camera locations, `r min(obs$observed_on)` to `r max(obs$observed_on)`.
Rejected rows during import: see the import report (C).

## Overview statistics

```{r}
knitr::kable(describe_species(con, "Reh"), digits = 1, caption = "Roe deer: age, weight, size")
plot_animals_per_species(obs)
plot_weight_boxplot(obs)
plot_age_groups(obs, "Wildkatze")
```

## Q1 – When are the animals active?

```{r}
plot_activity(con, "Wasserloch Nord")
```

## Q2 – When is the waterhole busy?

## Q3 – Do hikers disturb the animals?

```{r}
plot_hikers_vs_detections(grid)
model <- fit_disturbance_model(grid)
knitr::kable(rate_ratios(model), digits = 2, caption = "Rate ratios with 95 % confidence intervals")
```

## Q4 – Recommendation

## Limits of the data

```{r cleanup}
DBI::dbDisconnect(con)
```
````

Render it from the `r/` folder (Docker DB running, data imported):

```bash
cd r
quarto render report.qmd      # creates report.html (self-contained, can be e-mailed)
```

or press **Render** in RStudio. **Reproducible** means: fresh DB → import → render → the same numbers. Never type
numbers into the text by hand. Use inline R (`` `r nrow(obs)` ``) so the text updates itself.

## Week 6 – Hand-in

* Render the report on a fresh DB after the demo import. Put the key figures into the slides.
* Be ready to explain: `describe_species` parameters, why the grid has zeros, what a rate ratio is, why a
  negative binomial model (if overdispersed), and what the data **cannot** show.

## Hand-offs

| From/To | What | When |
|---|---|---|
| From A | view names + columns (`v_observation_detail`, `v_detections_per_hour`, `hiker_count`) | week 2 |
| From C | filled database (detections + hiker counts imported) | week 3 |
| To team | draft answers to Q1–Q3 with figures → team decides Q4 together | week 5 |
| To all | figures in `docs/img/` for README and slides | week 5–6 |
