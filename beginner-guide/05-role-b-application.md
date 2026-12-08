# 5. Role B – Web application & user interface

**You own:** everything in `web/` (`main.py`, `api_client.py`, `ui_logic.py`, `templates/`, `static/`),
`tests/test_ui_logic.py`. **Building block:** `docker/web.Dockerfile` and the `web` service in `compose.yaml`.
**Issues:** #5 start page + navigation, #6 dialogs 1–3, #7 table view + import screen.
**Extensions:** E1 (edit/delete/protect, with A), E9 (web variant with REST API, with C).
**Lecture links:** OOP (05), strings and formatting (07).

What the brief requires from you:

* start page with navigation to all functions
* **dialogs 1–3:** create species, location, observation, with **dropdowns filled from the database**
* **table view** with search, filter and paging, plus **edit and delete**
* **import screen:** choose a file, start the import, show the defect report (line + reason)
* show **C's validation messages directly in the forms**
* consistent, usable design (the old mock-ups are only a sketch)

## How your part works (read this first)

```text
Browser ──HTML form / HTMX request──► web/main.py (your FastAPI app, port 8080)
                                          │ calls
                                          ▼
                                    web/api_client.py ──HTTP JSON──► C's REST API (port 8000)
                                          ▲
                Jinja2 template  ◄────────┘ data (lists, errors)
```

* **FastAPI** receives the browser request and returns **HTML** produced by **Jinja2** templates.
* **HTMX** is a small JavaScript library. You add attributes like `hx-get="/observations"` to HTML, and it fetches
  a fragment of HTML and swaps it into the page, with no JavaScript to write. Use it for search, filter, paging,
  delete and the import report.
* You **never write SQL**, and the web app does not even connect to the database. All data comes from C's API
  through `ApiClient`. That is the layering the brief wants ("no SQL in the GUI").
* **Until C's API exists, use the `FakeApi`** from the tests (below). You can build all pages in weeks 1–2
  without waiting.

Run your app locally:

```bash
# venv activated; API running (docker compose up -d api) or not yet (then use tests)
uvicorn web.main:app --reload --port 8080
# open http://localhost:8080
```

---

## Week 1 – Skeleton: start page + navigation (issue #5)

1. Download HTMX once into `web/static/htmx.min.js` (from <https://htmx.org/docs/#installing>, "download a copy";
   use the 2.x version). A local copy means the demo works without internet.
2. Pick a simple look: either your own `style.css`, or a classless CSS like [Pico.css](https://picocss.com/)
   saved into `static/`.

`web/templates/base.html` (every page extends it):

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{% block title %}Wildlife camera traps{% endblock %}</title>
  <link rel="stylesheet" href="{{ url_for('static', path='style.css') }}">
  <script src="{{ url_for('static', path='htmx.min.js') }}" defer></script>
</head>
<body>
  <nav>
    <a href="/">Home</a>
    <a href="/species">Species</a>
    <a href="/locations">Locations</a>
    <a href="/observations">Observations</a>
    <a href="/import">Import</a>
  </nav>
  <main>{% block content %}{% endblock %}</main>
</body>
</html>
```

`web/main.py`, the week-1 version (only `/`), grows through the weeks:

```python
"""Web front end (Jinja2 + HTMX). Start locally with: uvicorn web.main:app --reload --port 8080"""

from html import escape
from pathlib import Path
from typing import Annotated

from fastapi import Depends, FastAPI, Form, Request, UploadFile
from fastapi.responses import HTMLResponse, RedirectResponse, Response
from fastapi.staticfiles import StaticFiles
from fastapi.templating import Jinja2Templates

from web.api_client import ApiClient, ApiError, get_api
from web.ui_logic import clamp_page, page_count

PAGE_SIZE = 25

BASE_DIR = Path(__file__).parent
app = FastAPI(title="Wildlife camera traps")
app.mount("/static", StaticFiles(directory=BASE_DIR / "static"), name="static")
templates = Jinja2Templates(directory=BASE_DIR / "templates")
Api = Annotated[ApiClient, Depends(get_api)]


@app.get("/", response_class=HTMLResponse)
def index(request: Request):
    return templates.TemplateResponse(request, "index.html")
```

`index.html`: `{% extends "base.html" %}{% block content %}<h1>Wildlife camera traps</h1>…{% endblock %}`.
Put a short explanation and big buttons to each function on the start page.

---

## Week 2 – API client + dialogs 1–3 (issue #6)

### `web/api_client.py` – your only door to the data

```python
"""Talks to the REST API. The web app never touches the database directly."""

import os
from functools import lru_cache

import httpx


class ApiError(Exception):
    def __init__(self, errors: list[str]) -> None:
        super().__init__("; ".join(errors))
        self.errors = errors


def _errors_from(response: httpx.Response) -> list[str]:
    detail = response.json().get("detail")
    if isinstance(detail, dict):  # our own format: {"errors": [...]}
        return detail["errors"]
    return [item["msg"] for item in detail]  # FastAPI's built-in 422 format


class ApiClient:
    def __init__(self, base_url: str) -> None:
        self._http = httpx.Client(base_url=base_url, timeout=30)

    def list_species(self) -> list[dict]:
        response = self._http.get("/species")
        response.raise_for_status()
        return response.json()

    def create_species(self, common_name: str, latin_name: str) -> dict:
        response = self._http.post(
            "/species", json={"common_name": common_name, "latin_name": latin_name}
        )
        if response.status_code in (409, 422):
            raise ApiError(_errors_from(response))
        response.raise_for_status()
        return response.json()

    def search_observations(self, **filters: str | int | None) -> dict:
        """Returns {"items": [...], "total": n}. Empty filters are not sent."""
        params = {key: value for key, value in filters.items() if value not in (None, "")}
        response = self._http.get("/observations", params=params)
        response.raise_for_status()
        return response.json()

    def delete_observation(self, observation_id: int) -> None:
        response = self._http.delete(f"/observations/{observation_id}")
        if response.status_code == 409:
            raise ApiError(_errors_from(response))
        response.raise_for_status()

    def upload_import(self, file_name: str, content: bytes) -> dict:
        response = self._http.post("/imports", files={"file": (file_name, content, "text/csv")})
        response.raise_for_status()
        return response.json()

    def error_report_csv(self, run_id: int) -> str:
        response = self._http.get(f"/imports/{run_id}/errors.csv")
        response.raise_for_status()
        return response.text

    # ... list_locations, create_location, create_observation, update_*, delete_*: same pattern


@lru_cache
def get_api() -> ApiClient:
    return ApiClient(os.environ.get("API_URL", "http://localhost:8000"))
```

### Dialog 1 – create species, with validation messages in the form

The pattern for **every** dialog: GET shows the empty form. POST sends it to the API. On success → redirect
(the "Post/Redirect/Get" pattern, so reloading does not submit twice). On error → show the same form again with the
messages **and the values the user typed**.

```python
@app.get("/species", response_class=HTMLResponse)
def species_page(request: Request, api: Api):
    return templates.TemplateResponse(
        request, "species.html", {"species": api.list_species(), "errors": [], "form": {}}
    )


@app.post("/species", response_class=HTMLResponse)
def species_create(
    request: Request,
    api: Api,
    common_name: Annotated[str, Form()] = "",
    latin_name: Annotated[str, Form()] = "",
):
    try:
        api.create_species(common_name, latin_name)
    except ApiError as exc:
        form = {"common_name": common_name, "latin_name": latin_name}
        return templates.TemplateResponse(
            request,
            "species.html",
            {"species": api.list_species(), "errors": exc.errors, "form": form},
            status_code=422,
        )
    return RedirectResponse("/species", status_code=303)
```

`web/templates/species.html`:

```html
{% extends "base.html" %}
{% block content %}
<h1>Species</h1>

<form method="post" action="/species">
  {% if errors %}
  <ul class="errors">
    {% for error in errors %}<li>{{ error }}</li>{% endfor %}
  </ul>
  {% endif %}
  <label>Common name <input name="common_name" value="{{ form.common_name or '' }}"></label>
  <label>Latin name <input name="latin_name" value="{{ form.latin_name or '' }}"></label>
  <button type="submit">Save</button>
</form>

<table>
  <thead><tr><th>Common name</th><th>Latin name</th></tr></thead>
  <tbody>
    {% for s in species %}
    <tr><td>{{ s.common_name }}</td><td><em>{{ s.latin_name }}</em></td></tr>
    {% endfor %}
  </tbody>
</table>
{% endblock %}
```

> Jinja2 **escapes** values automatically (`{{ … }}`), so a species name like `<script>` is shown as text and
> not executed. Never use `| safe` on user data.

### Dialog 2 – location: the same pattern (title, description, latitude, longitude). Use `<input type="number" step="0.00001">` for coordinates.

### Dialog 3 – observation with dropdowns from the database

The dropdowns come from the API, which reads the database. Never hard-code species names:

```html
<label>Species
  <select name="species" required>
    <option value="">– choose –</option>
    {% for s in species %}
    <option {% if s.common_name == form.species %}selected{% endif %}>{{ s.common_name }}</option>
    {% endfor %}
  </select>
</label>
<label>Location
  <select name="location" required>
    {% for l in locations %}
    <option {% if l.short_title == form.location %}selected{% endif %}>{{ l.short_title }}</option>
    {% endfor %}
  </select>
</label>
<label>Date <input type="date" name="date" value="{{ form.date or '' }}" required></label>
<label>Time <input type="time" name="time" step="1" value="{{ form.time or '' }}" required></label>
<label>Count <input type="number" name="count" min="1" value="{{ form.count or 1 }}"></label>
<label>Gender
  <select name="gender"><option value="">unknown</option><option>Female</option><option>Male</option></select>
</label>
<label>Weight (kg) <input type="number" name="est_weight_kg" step="0.1" value="{{ form.est_weight_kg or '' }}"></label>
<!-- est_age_years, est_size_cm, image_file, entered_by (E5 observer dropdown) -->
```

> Browsers often send `<input type="time">` as `05:30` (no seconds), but the validation expects `HH:MM:SS`.
> In your POST route, add the seconds before calling the API: `if len(time) == 5: time += ":00"`. Write a test for it.

Send the form fields with **the same names as the CSV columns** (`species`, `location`, `date`, `time`,
`count`, …). Then C can run exactly the same `validate_row` on them, and the error messages are identical
for the import and the form.

HTML attributes like `min="1"` and `required` are only a convenience, because the browser can be bypassed.
The real check is C's validation on the server. Test that messages from the API appear in the form.

---

## Week 3 – Table view with search, filter, paging, edit, delete (issue #7, E1)

### Pure helpers in `web/ui_logic.py` (easy to unit test)

```python
"""Small pure helpers for the pages; easy to unit test."""

import math


def page_count(total_rows: int, page_size: int) -> int:
    return max(1, math.ceil(total_rows / page_size))


def clamp_page(page: int, total_rows: int, page_size: int) -> int:
    return min(max(page, 1), page_count(total_rows, page_size))


def format_weight(value: float | None) -> str:
    return "–" if value is None else f"{value:.1f} kg"
```

### The table page – full page on normal visits, only the table for HTMX requests

```python
@app.get("/observations", response_class=HTMLResponse)
def observations_page(
    request: Request, api: Api, species: str = "", location: str = "", page: int = 1
):
    data = api.search_observations(
        species=species, location=location, page=page, page_size=PAGE_SIZE
    )
    context = {
        "items": data["items"],
        "total": data["total"],
        "page": clamp_page(page, data["total"], PAGE_SIZE),
        "pages": page_count(data["total"], PAGE_SIZE),
        "filters": {"species": species, "location": location},
        "species": api.list_species(),
    }
    # HTMX requests only need the table part, a normal visit gets the whole page
    is_htmx = request.headers.get("HX-Request") == "true"
    template = "partials/observation_rows.html" if is_htmx else "observations.html"
    return templates.TemplateResponse(request, template, context)


@app.delete("/observations/{observation_id}", response_class=HTMLResponse)
def observation_delete(request: Request, observation_id: int, api: Api):
    try:
        api.delete_observation(observation_id)
    except ApiError as exc:
        return HTMLResponse(f'<tr><td colspan="7" class="error">{escape(str(exc))}</td></tr>')
    return HTMLResponse("")  # HTMX replaces the row with nothing
```

`web/templates/observations.html`:

```html
{% extends "base.html" %}
{% block content %}
<h1>Observations</h1>

<form id="filters" hx-get="/observations" hx-target="#table" hx-trigger="change, submit"
      hx-push-url="true">
  <select name="species">
    <option value="">All species</option>
    {% for s in species %}
    <option {% if s.common_name == filters.species %}selected{% endif %}>{{ s.common_name }}</option>
    {% endfor %}
  </select>
  <input name="location" placeholder="Location" value="{{ filters.location }}">
  <button type="submit">Filter</button>
</form>

<div id="table">
  {% include "partials/observation_rows.html" %}
</div>
{% endblock %}
```

`web/templates/partials/observation_rows.html`:

```html
<p>{{ total }} observations · page {{ page }} of {{ pages }}</p>
<table>
  <thead>
    <tr><th>Date</th><th>Time</th><th>Species</th><th>Location</th><th>Count</th><th>Weight</th><th></th></tr>
  </thead>
  <tbody>
    {% for o in items %}
    <tr>
      <td>{{ o.observed_on }}</td><td>{{ o.observed_at }}</td><td>{{ o.species }}</td>
      <td>{{ o.location }}</td><td>{{ o.animal_count }}</td><td>{{ o.est_weight_kg or "–" }}</td>
      <td>
        <a href="/observations/{{ o.observation_id }}/edit">Edit</a>
        <button hx-delete="/observations/{{ o.observation_id }}" hx-confirm="Delete this observation?"
                hx-target="closest tr" hx-swap="outerHTML">Delete</button>
      </td>
    </tr>
    {% else %}
    <tr><td colspan="7">No observations match the filter.</td></tr>
    {% endfor %}
  </tbody>
</table>
<nav class="pager">
  {% if page > 1 %}
  <a hx-get="/observations?page={{ page - 1 }}" hx-include="#filters" hx-target="#table" href="#">« Previous</a>
  {% endif %}
  {% if page < pages %}
  <a hx-get="/observations?page={{ page + 1 }}" hx-include="#filters" hx-target="#table" href="#">Next »</a>
  {% endif %}
</nav>
```

What the HTMX attributes do: `hx-get` loads a URL, `hx-target` says where to put the answer, `hx-trigger` says
when (here: when a filter changes), `hx-include` sends the filter values along with the pager link,
`hx-push-url` updates the address bar so a reload keeps the filter, and `hx-confirm` asks before deleting.

For a text search box with live search: `<input name="q" hx-get="/observations" hx-trigger="keyup changed delay:300ms" hx-target="#table" hx-include="#filters">`.

**Edit (E1):** `/observations/{id}/edit` reuses `observation_form.html` pre-filled with the record (GET from the
API). POST → `PUT /observations/{id}`. **Protect records in use (E1):** when deleting a species or location in
use, the API answers 409 with A's message ("This species is used by observations and cannot be deleted.").
Show it next to the row, as in the delete route above. Optional: hide the delete button if the usage count > 0.

### Import screen (issue #7)

```python
@app.get("/import", response_class=HTMLResponse)
def import_page(request: Request):
    return templates.TemplateResponse(request, "import.html")


@app.post("/import", response_class=HTMLResponse)
async def import_upload(request: Request, file: UploadFile, api: Api):
    report = api.upload_import(file.filename or "upload.csv", await file.read())
    # HTMX swaps only this fragment into the page
    return templates.TemplateResponse(request, "partials/import_report.html", {"report": report})


@app.get("/import/{run_id}/errors.csv")
def import_errors_csv(run_id: int, api: Api) -> Response:
    return Response(
        content=api.error_report_csv(run_id),
        media_type="text/csv",
        headers={"Content-Disposition": f'attachment; filename="import-{run_id}-errors.csv"'},
    )
```

`import.html`:

```html
{% extends "base.html" %}
{% block content %}
<h1>Import detections</h1>
<form hx-post="/import" hx-encoding="multipart/form-data" hx-target="#report">
  <input type="file" name="file" accept=".csv" required>
  <button type="submit">Start import</button>
</form>
<div id="report"></div>
{% endblock %}
```

`partials/import_report.html`:

```html
<p><strong>{{ report.imported }}</strong> rows imported,
   <strong>{{ report.rejected | length }}</strong> rows rejected.</p>
{% if report.rejected %}
<a href="/import/{{ report.import_run_id }}/errors.csv">Download defect report (CSV)</a>
<table>
  <thead><tr><th>Line</th><th>Reason</th></tr></thead>
  <tbody>
    {% for row in report.rejected %}
    <tr><td>{{ row.line }}</td><td>{{ row.reason }}</td></tr>
    {% endfor %}
  </tbody>
</table>
{% endif %}
```

Add a second form for **hiker counts** (E4, `POST /imports/hikers`) and a small "Hikers per day" page
(`GET /hikers/daily`) with a table. That is C's extension, and you provide the screen.

Usability ideas that cost little: a loading indicator (`hx-indicator`), a success message after saving, dates
shown as `27.01.2025` with a Jinja filter, and consistent button colours.

---

## Testing your part – `tests/test_ui_logic.py`

You test (1) the pure helpers and (2) the routes with a **fake API**, so your tests need neither C's API nor a
database. FastAPI's `dependency_overrides` swaps the real `get_api` for the fake.

```python
import pytest
from fastapi.testclient import TestClient

from web.api_client import ApiError, get_api
from web.main import app
from web.ui_logic import clamp_page, format_weight, page_count


class FakeApi:
    def __init__(self) -> None:
        self.species = [{"species_id": 1, "common_name": "Rotfuchs", "latin_name": "Vulpes vulpes"}]

    def list_species(self) -> list[dict]:
        return self.species

    def create_species(self, common_name: str, latin_name: str) -> dict:
        if not common_name:
            raise ApiError(["missing value: common name"])
        return {"species_id": 2, "common_name": common_name, "latin_name": latin_name}

    def search_observations(self, **filters) -> dict:
        row = {
            "observation_id": 7, "observed_on": "2025-01-27", "observed_at": "22:15:54",
            "species": "Rotfuchs", "location": "Waldrand Ost", "animal_count": 1,
            "est_weight_kg": None,
        }  # fmt: skip
        return {"items": [row], "total": 30}

    def delete_observation(self, observation_id: int) -> None:
        raise ApiError(["This observation is referenced and cannot be deleted."])


@pytest.fixture
def client():
    app.dependency_overrides[get_api] = FakeApi
    yield TestClient(app)
    app.dependency_overrides.clear()


@pytest.mark.parametrize(("rows", "size", "expected"), [(0, 25, 1), (25, 25, 1), (26, 25, 2)])
def test_page_count(rows, size, expected):
    assert page_count(rows, size) == expected


def test_clamp_page_stays_in_range():
    assert clamp_page(99, total_rows=30, page_size=25) == 2
    assert clamp_page(0, total_rows=30, page_size=25) == 1


def test_format_weight():
    assert format_weight(None) == "–"
    assert format_weight(4.25) == "4.2 kg"


def test_species_page_lists_species(client):
    response = client.get("/species")
    assert response.status_code == 200
    assert "Rotfuchs" in response.text


def test_validation_message_is_shown_in_form(client):
    response = client.post("/species", data={"common_name": "", "latin_name": "Meles meles"})
    assert response.status_code == 422
    assert "missing value: common name" in response.text
    assert 'value="Meles meles"' in response.text


def test_observations_full_page_and_htmx_fragment(client):
    full = client.get("/observations?species=Rotfuchs&page=2")
    assert "<nav>" in full.text  # whole page with navigation
    assert "page 2 of 2" in full.text
    fragment = client.get("/observations?page=1", headers={"HX-Request": "true"})
    assert "<nav>" not in fragment.text
    assert "Rotfuchs" in fragment.text


def test_delete_error_is_shown_in_row(client):
    response = client.delete("/observations/7")
    assert "cannot be deleted" in response.text
```

(You may see a harmless `StarletteDeprecationWarning` about httpx from the TestClient. Ignore it or follow the hint.)

**What to test (B):** every page returns 200 · lists show API data · validation errors from the API appear in the
form *with the typed values kept* · successful POST redirects (303) · HTMX requests get the fragment, normal
requests the full page · paging helpers at the edges (0 rows, exactly one page, one row more) · delete error shown ·
import report shows line + reason. Also click through every page by hand before each PR.

---

## Your building block – `docker/web.Dockerfile` + `web` service

```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /srv
RUN useradd --create-home --uid 10001 appuser
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY web ./web
USER appuser
EXPOSE 8080
CMD ["uvicorn", "web.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

Service in `compose.yaml` (the full file is in chapter 8):

```yaml
  web:
    build:
      context: .
      dockerfile: docker/web.Dockerfile
    environment:
      API_URL: http://api:8000          # inside Docker, services find each other by name
    depends_on:
      api:
        condition: service_healthy
    ports:
      - "127.0.0.1:8080:8080"
```

Check: `docker compose up --build web` → <http://localhost:8080>. Inside Docker, `localhost` means *the
container itself*. That is why `API_URL` is `http://api:8000` and not `localhost`.

---

## Weeks 4–5 – Integration

* Switch from `FakeApi` to the real API: `docker compose up --build`, then click through every function with the
  real `data/detections_export.csv`.
* Agree on JSON field names with C (`observed_on` or `date`?) and write them into the contract. Most integration
  bugs are just mismatched names.
* Polish: consistent layout, clear messages, empty states ("No observations yet. Import a file first.").
* Optional (only if the core is solid): E3 thumbnails, E6 map of locations (e.g. Leaflet).

## Week 6 – Hand-in

* In the demo you click through: start page → import the unseen file → defect report → table filter → edit →
  try to delete a used species (message) → create an observation with an invalid value (message in the form).
* Be ready to explain: why the web app has no SQL, how HTMX swaps fragments, Post/Redirect/Get, and how the error
  messages reach the form.

## Hand-offs

| From/To | What | When |
|---|---|---|
| From C | API endpoints + JSON shapes (contract), error format `{"detail": {"errors": [...]}}` | week 2 (use FakeApi until then) |
| From A (via C) | search with filters/paging, `InUseError` → 409 | week 3 |
| To everyone | screenshots for the README and slides | week 5 |
