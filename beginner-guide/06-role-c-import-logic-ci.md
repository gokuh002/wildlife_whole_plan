# 6. Role C – Import, validation, logic, REST API & CI

**You own:** `app/validation.py`, `app/importer.py`, `app/services.py`, `app/cli.py`, `app/api/`,
`tests/test_validation.py`, `tests/test_import.py`, `tests/test_api.py`, `tests/fixtures/`.
**Building block:** `.github/workflows/ci.yml` (ruff, pytest, Bandit, pip-audit, Gitleaks, Trivy) and the **ruleset on `main`**.
You also own the shared config files (`pyproject.toml`, `requirements*.txt`, `.pre-commit-config.yaml`,
`.gitignore`, `.gitattributes`, `.dockerignore`), plus `docker/api.Dockerfile` and the `api` service.
**Issues:** #8 validation, #9 import + defect report, #10 services + REST API, #11 CI + ruleset.
**Extensions:** E2 plausibility ranges, E4 hiker counts, E9 REST API (with B).
**Lecture links:** functions (04), file I/O (06), strings, lambda, map, filter (07).

What the brief requires from you:

* import `detections_export.csv`: valid rows stored, faulty rows rejected **with line number and reason**
* validation rules as **small testable functions**: missing fields, unknown species or location, wrong date or
  time, count < 1, weight or size ≤ 0, duplicates
* **one** validation module, which B's dialogs use too
* import runs and rejected rows stored, report **downloadable as CSV**
* FastAPI endpoints for species, locations, observations and imports
* **at least 15 pytest tests**, with a small fixture file full of faulty rows
* the import must work for the **second, unseen export file** in the demo

Week 1 for you is chapter 3 (repo, issues, config files, first CI, ruleset). This chapter starts in week 2.

---

## Week 2 – Validation rules + faulty fixture file (issue #8, E2)

### 1. The "dirt museum": `tests/fixtures/detections_faulty.csv`

Make a small file with **one row per kind of error**. This is your test data. You never need the real file
or the database to test validation.

```text
species,location,date,time,count,gender,est_age_years,est_weight_kg,est_size_cm,image_file
Rotfuchs,Wanderweg Albtrauf,2025-01-27,22:15:54,1,Female,3.1,5.0,36,WA_20250127_221554.jpg
Wildkatze,Waldrand Ost,2025-05-29,18:42:08,2,Male,2.9,-1.0,34,WR_20250529_184208.jpg
Einhorn,Waldrand Ost,2025-02-08,04:08:07,1,Female,8.5,4.3,34,WR_20250208_040807.jpg
Wildkatze,Mond,2025-02-08,04:08:07,1,Female,8.5,4.3,34,XX_20250208_040807.jpg
Reh,Wasserloch Nord,2025-02-30,05:10:00,1,Female,4.0,22.0,70,WN_20250230_051000.jpg
Reh,Wasserloch Nord,2025-03-01,25:10:00,1,Female,4.0,22.0,70,WN_20250301_251000.jpg
Reh,Wasserloch Nord,2025-03-02,05:10:00,0,Female,4.0,22.0,70,WN_20250302_051000.jpg
,Wasserloch Nord,2025-03-03,05:10:00,1,Female,4.0,22.0,70,WN_20250303_051000.jpg
Reh,Wasserloch Nord,2025-03-04,05:10:00,1,Female,4.0,22.0,0,WN_20250304_051000.jpg
Rotfuchs,Wanderweg Albtrauf,2025-01-27,22:15:54,1,Female,3.1,5.0,36,WA_20250127_221554.jpg
Wildschwein,Wasserloch Nord,2025-04-01,03:00:00,3,Male,5,80,100,WN_20250401_030000.jpg,EXTRA
```

Line 2 is valid. Lines 3–12 are faulty: negative weight, unknown species, unknown location, 30 February, hour 25,
count 0, missing species, size 0, a duplicate of line 2, and too many columns.

**Look at the real `detections_export.csv` for other kinds of dirt** (search in VS Code for `-`, empty fields
`,,`, odd dates) and add one row for each new kind you find. The unseen file may contain kinds you have not seen.
Think about: a different date format (`27.01.2025`), comma decimals (`5,0`), extra spaces, wrong upper/lower case,
an empty line, a BOM at the start (files saved by Excel), `NaN`, missing columns, and semicolons instead of commas.

### 2. `app/validation.py` – small pure functions (tested)

Every rule has the same shape: `(row, refs) -> list[str]`. That makes them easy to test, easy to add, and easy to
combine with a list comprehension (lecture 07: map/filter/lambda; `functools.partial` fixes one argument).

```python
"""Validation rules: small, pure functions. Used by the importer AND by the web forms."""

import math
from collections.abc import Callable
from dataclasses import dataclass, field
from datetime import datetime
from functools import partial

REQUIRED_FIELDS = ("species", "location", "date", "time", "count")
GENDERS = {"Male", "Female", "Unknown"}

Row = dict[str, str | None]


@dataclass(frozen=True)
class Range:
    max_age_years: float
    min_weight_kg: float
    max_weight_kg: float
    min_size_cm: float
    max_size_cm: float


@dataclass(frozen=True)
class Refs:
    """Reference data loaded once from the database."""

    species: frozenset[str]
    locations: frozenset[str]
    ranges: dict[str, Range] = field(default_factory=dict)


def clean(row: Row, name: str) -> str:
    return (row.get(name) or "").strip()


def parse_number(value: str) -> float | None:
    """Text to float; None for empty, non-numeric, "nan" or "inf"."""
    try:
        number = float(value)
    except ValueError:
        return None
    return number if math.isfinite(number) else None


def check_column_count(row: Row, refs: Refs) -> list[str]:
    if None in row:  # csv.DictReader puts surplus values under the key None
        return ["too many values in this line"]
    return []


def check_required(row: Row, refs: Refs) -> list[str]:
    return [f"missing value: {name}" for name in REQUIRED_FIELDS if not clean(row, name)]


def check_species(row: Row, refs: Refs) -> list[str]:
    value = clean(row, "species")
    if value and value not in refs.species:
        return [f"unknown species: {value!r}"]
    return []


def check_location(row: Row, refs: Refs) -> list[str]:
    value = clean(row, "location")
    if value and value not in refs.locations:
        return [f"unknown location: {value!r}"]
    return []


def check_date(row: Row, refs: Refs) -> list[str]:
    value = clean(row, "date")
    if not value:
        return []
    try:
        datetime.strptime(value, "%Y-%m-%d")
    except ValueError:
        return [f"invalid date: {value!r} (expected YYYY-MM-DD)"]
    return []


def check_time(row: Row, refs: Refs) -> list[str]:
    value = clean(row, "time")
    if not value:
        return []
    try:
        datetime.strptime(value, "%H:%M:%S")
    except ValueError:
        return [f"invalid time: {value!r} (expected HH:MM:SS)"]
    return []


def check_count(row: Row, refs: Refs) -> list[str]:
    value = clean(row, "count")
    if not value:
        return []
    if not value.isdigit():
        return [f"count is not a whole number: {value!r}"]
    if int(value) < 1:
        return [f"count must be at least 1, got {value}"]
    return []


def check_positive(row: Row, refs: Refs, name: str) -> list[str]:
    value = clean(row, name)
    if not value:
        return []  # optional field
    number = parse_number(value)
    if number is None:
        return [f"{name} is not a number: {value!r}"]
    if number <= 0:
        return [f"{name} must be greater than 0, got {value}"]
    return []


def check_gender(row: Row, refs: Refs) -> list[str]:
    value = clean(row, "gender")
    if value and value not in GENDERS:
        return [f"unknown gender: {value!r}"]
    return []


def check_plausible(row: Row, refs: Refs) -> list[str]:
    """E2: values outside the species' plausible range."""
    limits = refs.ranges.get(clean(row, "species"))
    if limits is None:
        return []
    errors = []
    weight = parse_number(clean(row, "est_weight_kg"))
    if (
        weight is not None
        and weight > 0
        and not (limits.min_weight_kg <= weight <= limits.max_weight_kg)
    ):
        errors.append(
            f"weight {weight} kg is implausible "
            f"(expected {limits.min_weight_kg}-{limits.max_weight_kg})"
        )
    # ... same idea for size and age
    return errors


RULES: list[Callable[[Row, Refs], list[str]]] = [
    check_column_count,
    check_required,
    check_species,
    check_location,
    check_date,
    check_time,
    check_count,
    partial(check_positive, name="est_weight_kg"),
    partial(check_positive, name="est_size_cm"),
    check_gender,
    check_plausible,
]


def validate_row(row: Row, refs: Refs) -> list[str]:
    """Return all error messages for one row; an empty list means the row is valid."""
    return [message for rule in RULES for message in rule(row, refs)]
```

Still to add yourself: `est_age_years` must be ≥ 0 (a `check_non_negative` rule), and the plausibility checks for
size and age. Decide with the team whether `5,0` (comma decimal) is an error or should be converted, and document
it. **Why strict `strptime`?** `date.fromisoformat` also accepts things like week dates, and `time.fromisoformat`
accepts time zones. In an import, *surprising input should be rejected and reported*, not guessed.

### 3. `tests/test_validation.py` – one case per rule (tested)

`@pytest.mark.parametrize` turns one test function into many test cases. Each case counts towards the
"≥ 15 tests" requirement and shows up separately in the output.

```python
import pytest

from app.validation import Range, Refs, validate_row

REFS = Refs(
    species=frozenset({"Rotfuchs", "Wildkatze"}),
    locations=frozenset({"Waldrand Ost", "Wasserloch Nord"}),
    ranges={"Wildkatze": Range(16, 2.0, 8.0, 30, 50)},
)


def make_row(**changes: str) -> dict[str, str]:
    row = {
        "species": "Wildkatze", "location": "Waldrand Ost", "date": "2025-02-08",
        "time": "04:08:07", "count": "1", "gender": "Female", "est_age_years": "8.5",
        "est_weight_kg": "4.3", "est_size_cm": "34", "image_file": "WR_20250208_040807.jpg",
    }  # fmt: skip
    row.update(changes)
    return row


def test_valid_row_has_no_errors():
    assert validate_row(make_row(), REFS) == []


@pytest.mark.parametrize(
    ("changes", "expected"),
    [
        ({"species": ""}, "missing value: species"),
        ({"species": "Einhorn"}, "unknown species"),
        ({"location": "Mond"}, "unknown location"),
        ({"date": "2025-02-30"}, "invalid date"),
        ({"date": "08.02.2025"}, "invalid date"),
        ({"time": "25:10:00"}, "invalid time"),
        ({"time": "22:15:54+01:00"}, "invalid time"),
        ({"count": "0"}, "count must be at least 1"),
        ({"count": "-2"}, "count is not a whole number"),
        ({"count": "two"}, "count is not a whole number"),
        ({"est_weight_kg": "-1.0"}, "est_weight_kg must be greater than 0"),
        ({"est_size_cm": "0"}, "est_size_cm must be greater than 0"),
        ({"est_weight_kg": "5,0"}, "est_weight_kg is not a number"),
        ({"est_weight_kg": "nan"}, "est_weight_kg is not a number"),
        ({"gender": "Alien"}, "unknown gender"),
        ({"est_weight_kg": "40"}, "implausible"),
    ],
)
def test_faulty_value_is_reported(changes, expected):
    errors = validate_row(make_row(**changes), REFS)
    assert any(expected in e for e in errors), errors


def test_whitespace_around_values_is_accepted():
    assert validate_row(make_row(species="  Wildkatze "), REFS) == []
```

Work **test first** (this is also what the brief asks of Copilot Agent mode): add a case → see it fail
(`pytest -k count`) → write the rule → see it pass → commit.

---

## Weeks 2–3 – Importer + defect report (issue #9)

### 4. `app/importer.py` (tested)

Design choices that make it testable and robust:

* The importer receives a **text stream** and a **store** object. In tests the store is a tiny fake class. In the
  app it is A's `ObservationRepository`. (Python's `Protocol` describes "anything with `add_observation`".)
* Each row is validated. Valid rows are stored, faulty rows go into `report.rejected` as `(line, reason)`.
  **The import never crashes because of one bad row.**
* Duplicates are found by A's `UNIQUE` constraint (`DuplicateError`). That covers duplicates inside the file *and*
  rows that were already imported earlier (importing the same file twice → every row is reported as a duplicate).
* A database error on one row (`ConstraintError`) only rejects that row, thanks to A's savepoint.

```python
"""Import of detections_export.csv: valid rows are stored, faulty rows are reported."""

import csv
from datetime import date, time
from pathlib import Path
from typing import Protocol, TextIO

from app.models import ImportReport, NewObservation
from app.repository import ConstraintError, DuplicateError
from app.validation import Refs, Row, clean, parse_number, validate_row

EXPECTED_COLUMNS = (
    "species", "location", "date", "time", "count", "gender",
    "est_age_years", "est_weight_kg", "est_size_cm", "image_file",
)  # fmt: skip


class ObservationStore(Protocol):
    def add_observation(self, obs: NewObservation) -> int: ...


def to_observation(
    row: Row, species_ids: dict[str, int], location_ids: dict[str, int], run_id: int | None
) -> NewObservation:
    return NewObservation(
        species_id=species_ids[clean(row, "species")],
        location_id=location_ids[clean(row, "location")],
        observed_on=date.fromisoformat(clean(row, "date")),
        observed_at=time.fromisoformat(clean(row, "time")),
        animal_count=int(clean(row, "count")),
        gender=clean(row, "gender") or None,
        est_age_years=parse_number(clean(row, "est_age_years")),
        est_weight_kg=parse_number(clean(row, "est_weight_kg")),
        est_size_cm=parse_number(clean(row, "est_size_cm")),
        image_file=clean(row, "image_file") or None,
        import_run_id=run_id,
    )


def import_detections_stream(
    stream: TextIO,
    refs: Refs,
    species_ids: dict[str, int],
    location_ids: dict[str, int],
    store: ObservationStore,
    run_id: int | None = None,
) -> ImportReport:
    report = ImportReport(import_run_id=run_id)
    reader = csv.DictReader(stream)
    missing = [c for c in EXPECTED_COLUMNS if c not in (reader.fieldnames or [])]
    if missing:
        report.rejected.append((1, f"missing columns in header: {', '.join(missing)}"))
        return report

    for row in reader:
        line = reader.line_num  # header is line 1, first data row is line 2
        errors = validate_row(row, refs)
        if errors:
            report.rejected.append((line, "; ".join(errors)))
            continue
        try:
            store.add_observation(to_observation(row, species_ids, location_ids, run_id))
            report.imported += 1
        except DuplicateError:
            report.rejected.append((line, "duplicate: observation already stored"))
        except ConstraintError as exc:
            report.rejected.append((line, f"rejected by database: {exc}"))
    return report


def read_text(path: Path) -> str:
    raw = path.read_bytes()
    try:
        return raw.decode("utf-8-sig")  # also removes a BOM written by Excel
    except UnicodeDecodeError:
        return raw.decode("cp1252")
```

> `reader.line_num` counts physical lines read so far, so it gives the correct line number even after empty
> lines (which `DictReader` skips). If the unseen file uses `;` as a separator, look at `csv.Sniffer`. Detect it
> and **report it clearly** rather than silently rejecting every row.

### 5. `tests/test_import.py` – with a fake store, no database needed (tested)

```python
import io
from pathlib import Path

from app.importer import import_detections_stream, read_text
from app.models import ImportReport, NewObservation
from app.repository import DuplicateError
from app.validation import Refs

FIXTURES = Path(__file__).parent / "fixtures"
REFS = Refs(
    species=frozenset({"Rotfuchs", "Wildkatze", "Reh", "Wildschwein"}),
    locations=frozenset({"Wanderweg Albtrauf", "Waldrand Ost", "Wasserloch Nord"}),
)
SPECIES_IDS = {name: i for i, name in enumerate(sorted(REFS.species), start=1)}
LOCATION_IDS = {name: i for i, name in enumerate(sorted(REFS.locations), start=1)}


class FakeStore:
    """Stands in for ObservationRepository, so these tests need no database."""

    def __init__(self) -> None:
        self.saved: list[NewObservation] = []
        self.keys: set[tuple] = set()

    def add_observation(self, obs: NewObservation) -> int:
        key = (obs.species_id, obs.location_id, obs.observed_on, obs.observed_at)
        if key in self.keys:
            raise DuplicateError("duplicate")
        self.keys.add(key)
        self.saved.append(obs)
        return len(self.saved)


def run_import(path: Path) -> tuple[ImportReport, FakeStore]:
    store = FakeStore()
    stream = io.StringIO(read_text(path))
    report = import_detections_stream(stream, REFS, SPECIES_IDS, LOCATION_IDS, store)
    return report, store


def test_only_valid_row_is_imported():
    report, store = run_import(FIXTURES / "detections_faulty.csv")
    assert report.imported == 1
    assert len(store.saved) == 1


def test_every_faulty_row_is_rejected_with_line_number():
    report, _ = run_import(FIXTURES / "detections_faulty.csv")
    assert [line for line, _ in report.rejected] == [3, 4, 5, 6, 7, 8, 9, 10, 11, 12]


def test_duplicate_row_is_rejected():
    report, _ = run_import(FIXTURES / "detections_faulty.csv")
    assert (11, "duplicate: observation already stored") in report.rejected


def test_missing_column_rejects_whole_file(tmp_path):
    bad = tmp_path / "bad.csv"
    bad.write_text("species,location\nRotfuchs,Waldrand Ost\n", encoding="utf-8")
    report, _ = run_import(bad)
    assert report.imported == 0
    assert report.rejected[0][0] == 1
    assert "missing columns" in report.rejected[0][1]


def test_excel_bom_is_ignored(tmp_path):
    source = (FIXTURES / "detections_faulty.csv").read_text(encoding="utf-8")
    with_bom = tmp_path / "bom.csv"
    with_bom.write_text(source, encoding="utf-8-sig")
    report, _ = run_import(with_bom)
    assert report.imported == 1
```

**The real file as a smoke test:** add a test that imports `data/detections_export.csv` with the fake store and
checks that between 3 % and 6 % of the rows are rejected and that nothing crashes. It is a great early warning
when a rule is too strict.

### 6. `app/services.py` – the use cases (tested)

Services glue validation, importer and repositories together. They receive a connection and contain **no SQL**.

```python
"""Service layer: use cases that combine validation, import and repositories."""

import csv
import io

import psycopg

from app.importer import import_detections_stream, to_observation
from app.models import ImportReport, Species
from app.repository import (
    DuplicateError,
    ImportRunRepository,
    ObservationRepository,
    ReferenceRepository,
    SpeciesRepository,
)
from app.validation import Range, Refs, validate_row


class ValidationFailed(Exception):
    def __init__(self, errors: list[str]) -> None:
        super().__init__("; ".join(errors))
        self.errors = errors


def load_refs(conn: psycopg.Connection) -> Refs:
    ref_repo = ReferenceRepository(conn)
    ranges = {
        name: Range(*(float(v) for v in values)) for name, *values in ref_repo.species_ranges()
    }
    return Refs(
        species=frozenset(ref_repo.species_ids()),
        locations=frozenset(ref_repo.location_ids()),
        ranges=ranges,
    )


def list_species(conn: psycopg.Connection) -> list[Species]:
    return SpeciesRepository(conn).list_species()


def create_species(conn: psycopg.Connection, common_name: str, latin_name: str) -> int:
    errors = []
    if not common_name.strip():
        errors.append("missing value: common name")
    if not latin_name.strip():
        errors.append("missing value: latin name")
    if errors:
        raise ValidationFailed(errors)
    return SpeciesRepository(conn).add_species(common_name.strip(), latin_name.strip())


def create_observation(conn: psycopg.Connection, data: dict[str, str]) -> int:
    """Dialog 3: the same rules as the CSV import."""
    errors = validate_row(data, load_refs(conn))
    if errors:
        raise ValidationFailed(errors)
    ref_repo = ReferenceRepository(conn)
    obs = to_observation(data, ref_repo.species_ids(), ref_repo.location_ids(), run_id=None)
    try:
        return ObservationRepository(conn).add_observation(obs)
    except DuplicateError as exc:
        raise ValidationFailed([str(exc)]) from exc


def import_detections(conn: psycopg.Connection, file_name: str, text: str) -> ImportReport:
    ref_repo = ReferenceRepository(conn)
    runs = ImportRunRepository(conn)
    run_id = runs.start(file_name)
    report = import_detections_stream(
        io.StringIO(text),
        refs=load_refs(conn),
        species_ids=ref_repo.species_ids(),
        location_ids=ref_repo.location_ids(),
        store=ObservationRepository(conn),
        run_id=run_id,
    )
    runs.finish(run_id, report.imported, report.rejected)
    return report


def error_report_csv(conn: psycopg.Connection, run_id: int) -> str:
    out = io.StringIO()
    writer = csv.writer(out)
    writer.writerow(["line", "reason"])
    writer.writerows(ImportRunRepository(conn).errors(run_id))
    return out.getvalue()
```

---

## Week 3 – REST API (issue #10, E9)

### 7. `app/api/schemas.py` – request/response shapes (shown in `/docs`)

```python
"""Request and response shapes of the REST API (shown in /docs)."""

from pydantic import BaseModel


class SpeciesIn(BaseModel):
    common_name: str
    latin_name: str


class SpeciesOut(BaseModel):
    species_id: int
    common_name: str
    latin_name: str


class ObservationIn(BaseModel):
    """Same field names as the CSV columns, as text, so validate_row can check them."""

    species: str = ""
    location: str = ""
    date: str = ""
    time: str = ""
    count: str = ""
    gender: str = ""
    est_age_years: str = ""
    est_weight_kg: str = ""
    est_size_cm: str = ""
    image_file: str = ""


class RejectedRow(BaseModel):
    line: int
    reason: str


class ImportReportOut(BaseModel):
    import_run_id: int | None
    imported: int
    rejected: list[RejectedRow]
```

`ObservationIn` deliberately uses **text** fields with CSV names. If it used `int`/`date` types, FastAPI would
reject bad input with its *own* messages before your rules run, and the form and import messages would differ.

### 8. `app/api/main.py` (tested)

```python
"""REST API (E9). Start locally with: uvicorn app.api.main:app --reload"""

from dataclasses import asdict
from datetime import date
from typing import Annotated

import psycopg
from fastapi import Depends, FastAPI, HTTPException, Query, Response, UploadFile

from app import services
from app.api.schemas import ImportReportOut, ObservationIn, RejectedRow, SpeciesIn, SpeciesOut
from app.db import get_conn
from app.repository import InUseError, ObservationRepository, SpeciesRepository

app = FastAPI(title="Wildlife camera traps API")
Conn = Annotated[psycopg.Connection, Depends(get_conn)]


@app.get("/health")
def health() -> dict[str, str]:
    return {"status": "ok"}


@app.get("/species", response_model=list[SpeciesOut])
def list_species(conn: Conn):
    return services.list_species(conn)


@app.post("/species", response_model=SpeciesOut, status_code=201)
def create_species(body: SpeciesIn, conn: Conn):
    try:
        new_id = services.create_species(conn, body.common_name, body.latin_name)
    except services.ValidationFailed as exc:
        raise HTTPException(status_code=422, detail={"errors": exc.errors}) from exc
    return SpeciesOut(species_id=new_id, common_name=body.common_name, latin_name=body.latin_name)


@app.delete("/species/{species_id}", status_code=204)
def delete_species(species_id: int, conn: Conn) -> None:
    try:
        SpeciesRepository(conn).delete_species(species_id)
    except InUseError as exc:
        raise HTTPException(status_code=409, detail={"errors": [str(exc)]}) from exc


@app.get("/observations")
def list_observations(
    conn: Conn,
    species: str | None = None,
    location: str | None = None,
    date_from: Annotated[date | None, Query(alias="from")] = None,
    date_to: Annotated[date | None, Query(alias="to")] = None,
    page: Annotated[int, Query(ge=1)] = 1,
    page_size: Annotated[int, Query(ge=1, le=200)] = 25,
) -> dict:
    items, total = ObservationRepository(conn).search(
        species, location, date_from, date_to, page, page_size
    )
    return {"items": [asdict(item) for item in items], "total": total}


@app.post("/observations", status_code=201)
def create_observation(body: ObservationIn, conn: Conn) -> dict[str, int]:
    try:
        new_id = services.create_observation(conn, body.model_dump())
    except services.ValidationFailed as exc:
        raise HTTPException(status_code=422, detail={"errors": exc.errors}) from exc
    return {"observation_id": new_id}


@app.post("/imports", response_model=ImportReportOut)
async def create_import(file: UploadFile, conn: Conn):
    raw = await file.read()
    try:
        text = raw.decode("utf-8-sig")
    except UnicodeDecodeError:
        text = raw.decode("cp1252")
    report = services.import_detections(conn, file.filename or "upload.csv", text)
    return ImportReportOut(
        import_run_id=report.import_run_id,
        imported=report.imported,
        rejected=[RejectedRow(line=line, reason=reason) for line, reason in report.rejected],
    )


@app.get("/imports/{run_id}/errors.csv")
def download_errors(run_id: int, conn: Conn) -> Response:
    return Response(
        content=services.error_report_csv(conn, run_id),
        media_type="text/csv",
        headers={"Content-Disposition": f'attachment; filename="import-{run_id}-errors.csv"'},
    )
```

Still to add: locations (GET/POST/PUT/DELETE), `PUT/DELETE /observations/{id}`, `PUT /species/{id}`, hiker
imports (E4). All follow the same pattern. Try it: `uvicorn app.api.main:app --reload`, then open
<http://localhost:8000/docs> and use **"Try it out"** on each endpoint. The automatic docs are part of the E9
requirement and great for the demo.

**HTTP status codes to use:** 200 OK · 201 created · 204 deleted (no body) · 404 not found · 409 conflict
(in use / duplicate) · 422 validation failed. Always send errors as `{"detail": {"errors": [...]}}`, as agreed in #1.

### 9. `tests/test_api.py` – endpoints against the test database (tested)

`dependency_overrides` replaces the real connection with A's rolled-back test connection.

```python
from pathlib import Path

import psycopg
import pytest
from fastapi.testclient import TestClient

from app.api.main import app
from app.db import get_conn


@pytest.fixture
def client(conn: psycopg.Connection):
    app.dependency_overrides[get_conn] = lambda: conn  # use the rolled-back test connection
    yield TestClient(app)
    app.dependency_overrides.clear()


def test_create_species_with_empty_name_returns_errors(client):
    response = client.post("/species", json={"common_name": "", "latin_name": "Meles meles"})
    assert response.status_code == 422
    assert response.json()["detail"]["errors"] == ["missing value: common name"]


def test_import_returns_report(client):
    fixture = Path(__file__).parent / "fixtures" / "detections_faulty.csv"
    with fixture.open("rb") as f:
        response = client.post("/imports", files={"file": ("faulty.csv", f, "text/csv")})
    body = response.json()
    assert response.status_code == 200
    assert body["imported"] == 1
    assert len(body["rejected"]) == 10
    csv_text = client.get(f"/imports/{body['import_run_id']}/errors.csv").text
    assert csv_text.startswith("line,reason")


def test_create_observation_uses_import_rules(client):
    good = {"species": "Reh", "location": "Wasserloch Nord", "date": "2025-04-02",
            "time": "05:30:00", "count": "2"}  # fmt: skip
    assert client.post("/observations", json=good).status_code == 201
    bad = {**good, "count": "0", "est_weight_kg": "-1"}
    response = client.post("/observations", json=bad)
    assert response.status_code == 422
    assert response.json()["detail"]["errors"] == [
        "count must be at least 1, got 0",
        "est_weight_kg must be greater than 0, got -1",
    ]
    assert client.post("/observations", json=good).json()["detail"]["errors"] == [
        "This observation is already stored."
    ]
```

### 10. E4 – hiker counts (sketch; adapt the column names to the real header of `hiker_counts.csv`)

Same structure as the detections importer: `validate_hiker_row(row, refs)` (location known, date valid, hour
0–23, hikers integer ≥ 0) → `HikerCountRepository.add_count(...)` → report. Endpoints: `POST /imports/hikers` and
`GET /hikers/daily?location=` (reads A's view `v_hikers_per_day`). A small command line tool helps for the demo
and for D:

```python
"""Command line: python -m app.cli import-hikers data/hiker_counts.csv"""

import sys
from pathlib import Path

import psycopg

from app import services
from app.db import database_url
from app.importer import read_text


def main(argv: list[str]) -> int:
    if len(argv) != 3 or argv[1] not in ("import-detections", "import-hikers"):
        print("usage: python -m app.cli import-detections|import-hikers <file.csv>")
        return 2
    path = Path(argv[2])
    if argv[1] == "import-detections":
        run = services.import_detections
    else:
        run = services.import_hiker_counts
    with psycopg.connect(database_url()) as conn:
        report = run(conn, path.name, read_text(path))
    print(f"imported {report.imported}, rejected {len(report.rejected)}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main(sys.argv))
```

In Docker: `docker compose exec api python -m app.cli import-hikers /data/hiker_counts.csv` (the `api` service
mounts `./data` read-only at `/data`, see below).

**What to test (C), ≥ 15 tests:** every validation rule (parametrised) · valid row has no errors · whitespace
accepted · importer: only valid rows stored, correct line numbers, duplicates, missing columns, BOM, empty file,
cp1252 file · real file smoke test · API: 422 with messages, 409 for in-use, import report + CSV download,
filter/paging parameters · hiker import (E4) · plausibility (E2).

---

## Your building blocks

### 11. `docker/api.Dockerfile` and `.dockerignore`

```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /srv
RUN useradd --create-home --uid 10001 appuser
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app
USER appuser
EXPOSE 8000
CMD ["uvicorn", "app.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

`.dockerignore` (keeps secrets and junk out of images, and makes builds faster):

```text
.git
.env
.venv
**/__pycache__
.pytest_cache
.ruff_cache
r/
data/
docs/
tests/
```

`api` service in `compose.yaml`:

```yaml
  api:
    build:
      context: .
      dockerfile: docker/api.Dockerfile
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - ./data:/data:ro                  # for the CLI import of hiker_counts.csv
    ports:
      - "127.0.0.1:8000:8000"
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]
      interval: 10s
      timeout: 5s
      retries: 5
```

### 12. The full CI pipeline (issue #11)

`.github/workflows/ci.yml`. Every job must be green on every PR:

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
    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test        # throwaway CI password, not a real secret
          POSTGRES_DB: wildlife_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U test"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10
    env:
      TEST_DATABASE_URL: postgresql://test:test@localhost:5432/wildlife_test
      DATABASE_URL: postgresql://test:test@localhost:5432/wildlife_test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - name: Install
        run: pip install -r requirements.txt -r requirements-dev.txt
      - name: Ruff lint
        run: ruff check .
      - name: Ruff format
        run: ruff format --check .
      - name: Tests with coverage
        run: pytest --cov --cov-report=term-missing --cov-fail-under=60
      - name: Bandit
        run: bandit -r app web
      - name: pip-audit
        run: pip-audit -r requirements.txt -r requirements-dev.txt

  gitleaks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0                 # scan the whole history, not just the last commit
      - uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Compose file is valid
        run: cp .env.example .env && docker compose config --quiet
      - name: Build images
        run: |
          docker build -f docker/api.Dockerfile -t wildlife-api:ci .
          docker build -f docker/web.Dockerfile -t wildlife-web:ci .
      - name: Trivy scan
        run: |
          for image in wildlife-api:ci wildlife-web:ci; do
            docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.58.1 \
              image --exit-code 1 --severity HIGH,CRITICAL --ignore-unfixed "$image"
          done

  r:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: r
    steps:
      - uses: actions/checkout@v4
      - run: sudo apt-get update && sudo apt-get install -y libpq-dev
      - uses: r-lib/actions/setup-r@v2
        with:
          use-public-rspm: true          # fast prebuilt Linux packages
      - uses: r-lib/actions/setup-renv@v2
        with:
          working-directory: r
      - name: testthat
        run: Rscript -e 'testthat::test_dir("tests", stop_on_failure = TRUE)'
```

Notes:

* The **`postgres` service** gives the tests a real PostgreSQL 17 database. A's `conftest.py` builds it from
  `schema.sql` + `seed.sql`.
* **Gitleaks** scans the whole history. `gitleaks-action` is free for repositories under a personal account.
  For a repository in a GitHub *organization* it needs a free license key (`GITLEAKS_LICENSE` secret) from gitleaks.io.
* **Trivy** is only needed because we build our own images. If it finds a HIGH/CRITICAL issue in the base image,
  rebuild (newer `python:3.12-slim` patch) or bump the package. Don't hide it.
* Add the jobs `python`, `gitleaks`, `docker`, `r` as **required status checks** in the ruleset (chapter 3.9) once
  each has run once.
* Use the `python` job first in week 1 (chapter 3). Add `gitleaks` in week 1–2, `docker` when the Dockerfiles exist
  (week 3–4), and `r` when D has `renv.lock` (week 2).

**"Findings are fixed, not suppressed."** If Bandit or ruff flags a line you are *sure* is fine, use a line-level
exception **with a reason**, e.g. `# noqa: S608 – static SQL, values are parameters`. Never disable a rule globally,
and never let Copilot "fix" CI by editing `ci.yml` or deleting tests.

---

## Weeks 4–5 – Integration

* Run the import with the real `data/detections_export.csv` through the web screen. Compare the rejected count with
  your own expectation (3–5 %) and read 10 random reasons. Are they all real errors?
* **Write your own "unseen file"**: copy 50 rows, mess them up in new ways (in a *copy*, never the original), and
  import it. Every surprise you find now is one less in the demo.
* Make sure B's forms show your messages. Check the error format with B.
* Keep CI fast (< 5 min) and green. Help teammates read CI logs (Actions tab → failed job → expand the red step).

## Week 6 – Hand-in

* Rehearse the demo import with a fresh DB at least twice.
* Be ready to explain: one validation rule and its test, how line numbers are computed, how duplicates are detected,
  what each CI tool checks (ruff = style/bugs, pytest = behaviour, Bandit = insecure code, pip-audit = vulnerable
  packages, Gitleaks = secrets, Trivy = vulnerable image contents), and what the ruleset enforces.

## Hand-offs

| To | What | When |
|---|---|---|
| B | API endpoints, JSON field names, error format; `/docs` link | week 2 (contract), week 3 (running) |
| A | which repository methods you need (`ReferenceRepository`, `ImportRunRepository`) | week 2 |
| D | a filled database (run the import) + hiker counts imported (E4) | week 3 |
| Everyone | CI status and how to fix common failures (ruff format, failing test) | from week 1 |
