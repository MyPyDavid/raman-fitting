# raman-fitting v2 — Architecture Blueprint

Status: draft for discussion
Context: PR #28 (`dev-081`) restructured the package but is unfinished. This blueprint
defines the target design for a modern 1.0: a django-app-style package with a
relational catalog (SQLite via Django), a columnar array store (Parquet), and an
optional web layer with background fitting tasks.

---

## 1. Goals and non-goals

**Goals**

- Batch processing and deconvolution of Raman spectra, reproducible and auditable:
  every fit result traces back to the exact input data, preprocessing pipeline and
  model specification that produced it.
- Sample/measurement metadata and fit metadata in a relational database.
- Spectra and fitted curves as columnar data, queryable across thousands of files.
- A web app later, on the same domain code the CLI uses.
- The scientific core stays installable and usable **without** Django.

**Non-goals (for 1.0)**

- Multi-user, multi-tenant hosting (Postgres migration is a settings change later).
- Live instrument acquisition / streaming.
- Replacing lmfit with a custom optimizer.

---

## 2. High-level architecture

Four layers; dependencies point strictly downward.

```
┌──────────────────────────────────────────────────────────┐
│  interfaces:  cli/ (Typer)          web/ (Django)        │
├──────────────────────────────────────────────────────────┤
│  services:    fitting/  exports/  analysis (DuckDB)      │
├──────────────────────────────────────────────────────────┤
│  domain:      samples/  spectra/  processing/ peakmodels/│
├──────────────────────────────────────────────────────────┤
│  core/ (types, hashing, settings, region definitions)    │
├──────────────────────────────────────────────────────────┤
│  persistence:  catalog/ (Django ORM, SQLite)             │
│                arraystore/ (Parquet)                     │
└──────────────────────────────────────────────────────────┘
```

Rules:

- `core/` and the domain apps import **no Django, no Django settings**, and no
  persistence code. They define repository *protocols* (interfaces).
- `catalog/` (a Django app) implements the repository protocols with the ORM.
  It is the only code that imports Django models.
- `arraystore/` is the only code that reads/writes Parquet.
- DuckDB is a **query engine, not the storage engine**: it reads Parquet directly
  and can `ATTACH` the SQLite catalog for cross-store joins. It is an optional
  dependency used by `exports/` and analysis commands only.
- Both the CLI and the web app call the same service functions
  (e.g. `fitting.services.run_fit`). A web task is a thin wrapper around a service.

---

## 3. Package layout

```
src/raman_fitting/
  core/          # RegionNames, region limits, shared types, hashing, errors,
                 # pydantic-settings, package version
  samples/       # SampleMetaData, filename parsing, sample/measurement domain
                 # logic; repository protocols
  spectra/       # file readers/parsers (from imports/spectrum/fileparsers),
                 # Spectrum domain object, SpectrumStore protocol
  processing/    # named pipeline steps: despike, window, baseline, normalize,
                 # filter; PipelineSpec + registry; pipeline hashing
  peakmodels/    # ModelSpec (pydantic, serializable), peak registry,
                 # ModelSpec -> lmfit.Model builder
  fitting/       # FitRun orchestration, lmfit adapter, parameter/ratio
                 # computation, services (run_fit, run_batch)
  exports/       # plots, Excel/CSV/Parquet export, reports; built from
                 # catalog/arraystore queries
  catalog/       # Django app: models, migrations, admin, repositories
  arraystore/    # Parquet writer/reader, path layout, DuckDB query helpers
  cli/           # Typer app
  web/           # Django *project* later: settings, views, templates, tasks.py
```

This maps the good parts of `dev-081` onto the new shape:

| dev-081 module                          | v2 home                          |
|-----------------------------------------|----------------------------------|
| `imports/spectrum/fileparsers/*`        | `spectra/` (keep as-is, well factored) |
| `imports/samples/`, `imports/files/`    | `samples/`                       |
| `imports/files/index/*` + `utils/loaders.py`, `utils/writers.py` (tablib) | deleted; replaced by `catalog/` |
| `processing/*`                          | `processing/` (steps become named pipeline stages) |
| `models/deconvolution/*` (BasePeak, BaseLMFitModel) | `peakmodels/` (classes → data specs) |
| `models/fit_models.py`, `post_deconvolution/*` | `fitting/`               |
| `delegators/*`                          | deleted; orchestration moves to `fitting/services.py` and `cli/` |
| `exports/*`                             | `exports/` (rebuilt on queries)  |
| `interfaces/typer_*`                    | `cli/`                           |

---

## 4. Distribution and dependency strategy

**Decision (recommended): one distribution, Django as an optional extra.**

- `pip install raman-fitting` → core compute, no Django. CLI `run`, `parse`,
  model inspection work standalone; results go to Parquet + a lightweight JSON
  sidecar, or require a catalog only for the persistence commands.
- `pip install raman-fitting[catalog]` → adds Django; enables `catalog` commands
  (`index`, `show`, `results`), the admin, and the web app.

The CLI bootstraps Django lazily:

```python
def setup_catalog():
    import django
    from raman_fitting.catalog import settings as cat_settings
    import os
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", cat_settings.SETTINGS_MODULE)
    django.setup()
```

Catalog commands print a hint (`pip install raman-fitting[catalog]`) when Django
is missing, instead of crashing on import.

Rationale: existing users keep a dependency-light package; the web app gets the
Django ORM, migrations and admin; the catalog schema is defined exactly once.
The alternative (hard Django dependency) is simpler but punishes library users;
two separate distributions double the release work for little gain at this size.

---

## 5. Data model

### 5.1 Identity is content-addressed

- `measurement_hash` = SHA-256 of the source file bytes → dedup on ingest.
- `spectrum_id` = SHA-256 of (measurement_hash, region, kind, pipeline_hash,
  array bytes) → processed spectra are reproducible and cacheable.
- `run_hash` = SHA-256 of (spectrum_id, model_spec_hash, fit_kwargs hash) →
  fits are **idempotent**: re-running an interrupted or repeated fit finds the
  existing result. This is what makes at-least-once task execution safe.
- `pipeline_hash`, `model_spec_hash` = SHA-256 of canonical JSON of the spec.

Array bytes hashing: `hashlib.sha256(arr.tobytes())` on float64 arrays with
fixed dtype/endianness (replaces the float-string join in `dev-081`).

### 5.2 Catalog (Django models on SQLite)

```
Sample            sample_id (unique), group_name, substrate, notes, created_at
Measurement       sample FK, position, source_path, file_hash (unique),
                  filetype, instrument_meta (JSON), acquired_at, created_at
Spectrum          id = spectrum_hash (PK), measurement FK, kind
                  (raw|processed|baseline|...), region, n_points,
                  x_min, x_max, pipeline FK (null for raw), parquet_path,
                  created_at
PipelineSpec      name, version, steps (JSON), hash (unique)
ModelSpec         name, version, region, peaks (JSON), hash (unique)
FitRun            run_hash (unique, PK), spectrum FK, model_spec FK,
                  status (pending|running|success|failed), fit_kwargs (JSON),
                  lmfit_version, scipy_version, numpy_version,
                  started_at, finished_at, message
FitParameter      run FK, component (peak name), name, value, stderr,
                  min, max, vary
FitMetric         run FK, success, nfev, chi2, redchi, aic, bic
```

Peak ratios (D/G, D′/G, …) are **derived**: expose them as SQL views or compute
in queries/exports, not as stored columns. If they later become a bottleneck,
materialize them as a `PeakRatio` table populated from `FitParameter`.

Notes:

- lmfit `ModelResult` objects are *not* pickled into the DB. Everything needed
  to reconstruct the fit (params, metrics, versions, spec hash) is stored
  relationally; curves go to Parquet. This avoids pickling lmfit internals and
  keeps the catalog diffable/queryable.
- Django `JSONField` works on SQLite (json1 extension, enabled in Django's
  bundled-support matrix).

### 5.3 Array store (Parquet)

Layout, one file per logical entity, immutable and append-only:

```
datastore/
  spectra/raw/<spectrum_hash>.parquet
  spectra/processed/<spectrum_hash>.parquet
  fits/<run_hash>/data.parquet        # columns: x, y_obs, y_fit, residual,
                                      #          component (null = total)
```

- One file per spectrum/run keeps the catalog row (`parquet_path`) the single
  source of truth for lookup — no hive-partition ambiguity. Files are never
  edited; reruns write new content under a new content hash.
- Rows are in tidy long format; DuckDB/Polars pivot to wide on demand.
- For very large batch sets (10⁵+ spectra), add hive partitioning
  (`kind=/date=`) as a later optimization; the `arraystore` API hides it.

`arraystore` API (used by domain services, never by Django):

```python
class ArrayStore(Protocol):
    def write_spectrum(self, spectrum_id: str, df: pl.DataFrame) -> str: ...
    def read_spectrum(self, spectrum_id: str) -> pl.DataFrame: ...
    def write_fit_curves(self, run_hash: str, df: pl.DataFrame) -> str: ...
    def read_fit_curves(self, run_hash: str) -> pl.DataFrame: ...
```

### 5.4 Query layer (DuckDB + Polars, optional)

```sql
ATTACH 'catalog.sqlite' AS cat (TYPE sqlite);
SELECT m.sample_id, p.value AS d_g_ratio
FROM cat.catalog_fitparameter p
JOIN cat.catalog_fitmetric ft ON ft.fitrun_id = p.fitrun_id ...
```

Typical uses: cross-spectrum aggregates (mean intensity over positions of a
sample), param tables for export, ad-hoc analysis notebooks. Polars (lazy)
does the transforms; `.to_numpy()` at the lmfit boundary; `.to_pandas()`
offered for user convenience.

---

## 6. Domain apps

### 6.1 `processing/` — explicit pipelines

Each step is a named, parameterized, registered transform:

```python
class PipelineStep(BaseModel):
    name: Literal["despike", "window", "baseline", "normalize", "filter"]
    params: dict[str, Any]

class PipelineSpec(BaseModel):
    name: str
    version: str
    steps: list[PipelineStep]
```

- `processing.registry` maps `name → callable(df, params) -> df` operating on a
  Polars DataFrame (numpy inside each step where scipy needs it).
- The pipeline hash is stamped on every processed spectrum, so "what processing
  produced this?" is answerable from the catalog.
- Port `dev-081` `processing/*` functions into steps; keep their algorithms
  unchanged initially (validated by characterization tests).

### 6.2 `peakmodels/` — models as data, not classes

`dev-081`'s `BasePeak`/`BaseLMFitModel` class hierarchy becomes a pydantic spec:

```python
class PeakSpec(BaseModel):
    name: str                 # "D", "G", "Dprime"
    lineshape: Literal["lorentzian", "gaussian", "voigt", "pseudovoigt"]
    center: ParamSpec         # init, min, max, vary
    sigma: ParamSpec
    amplitude: ParamSpec

class ModelSpec(BaseModel):
    name: str                 # "first_order_2peaks"
    version: str
    region: RegionNames
    peaks: list[PeakSpec]
    include_substrate: bool = False
```

A small builder (`spec_to_lmfit(spec) -> lmfit.Model`) constructs the composite
model, replacing `lmfit_parameter.construct_lmfit_model_from_components`.
Default model definitions live as TOML/Python specs in `peakmodels/definitions/`,
replacing `config/default_models`. Because specs are serializable and hashed,
the catalog can always answer "which model version produced this result".

### 6.3 `fitting/` — services and orchestration

```python
def run_fit(spectrum_id, model_spec_hash, fit_kwargs) -> FitOutcome:
    # 1. resolve catalog rows (spectrum, model spec)
    # 2. short-circuit if run_hash exists with status=success (idempotency)
    # 3. load arrays from arraystore, build lmfit model, fit
    # 4. write curves to arraystore, params/metrics to catalog
```

`run_batch(selection)` iterates over a sample/region selection. Port
`calculate_params.py` / `parameter_ratio_funcs.py` here as pure functions over
`FitParameter` rows. The `delegators/` layer of `dev-081` dissolves into these
services plus CLI argument handling.

---

## 7. Web layer (later phase)

- Django **project** in `web/` (settings, urls, templates) plus `tasks.py` in
  the relevant apps. The `catalog/` app is independent of the project so the
  CLI can mount it.
- Admin gives free browsing of samples, measurements, runs and parameters —
  an early, cheap win; consider shipping the admin before custom views.
- **Tasks (Django 6 tasks framework):**
  - Django 6.0 ships only `ImmediateBackend` and `DummyBackend`
    (dev/test). Production needs a third-party backend + worker process.
  - SQLite has no `SELECT … FOR UPDATE SKIP LOCKED`; verify the chosen
    backend's SQLite fallback (django-ox documents a compare-and-set fallback;
    django-database-task lists only PostgreSQL/MySQL). Re-evaluate at
    integration time — these packages are young.
  - Fits are CPU-bound: run several worker processes with concurrency 1
    (thread pools only help I/O-bound work).
  - Tasks must be idempotent; `run_fit(run_hash)` is idempotent by design
    (§5.1), so at-least-once execution is safe.
- **SQLite operations:** enable WAL mode and a generous busy timeout via
  Django's `OPTIONS`/pragmas; keep write transactions short; workers compute
  first and write once at the end. Move to Postgres (settings + re-migrate)
  when concurrency demands it.

---

## 8. Testing strategy

1. **Characterization tests first**: run the existing `make_examples` pipeline
   on the bundled example data on `dev-081`, snapshot fitted parameters, and
   assert v2 matches within tolerance. This is the safety net for steps 2–5.
2. Unit tests per app mirroring the layout; parser tests reused from
   `dev-081` `tests/`.
3. Repository tests run against an in-memory/file SQLite and a tmp Parquet dir.
4. Idempotency test: run the same fit twice, assert one `FitRun` row.
5. Pipeline tests assert hashes are stable across reruns.

---

## 9. Migration path

1. **Freeze behavior** with characterization tests on example data (§8.1).
2. Extract `core/`, `samples/` (filename parser first — least risky), and port
   `spectra/` parsers unchanged.
3. Introduce `arraystore/` + `Spectrum` behind repository protocols; keep
   existing in-memory flow working in parallel.
4. Convert peak classes to `ModelSpec`; verify fitted parameters match the old
   classes on example data.
5. Add `catalog/` (Django models, migrations, admin) and `fitting/services.py`;
   delete `delegators/` and the tablib index.
6. Rebuild `exports/` on catalog queries; add DuckDB analysis helpers.
7. Release **0.9** with a deprecation shim for the old import paths, then
   **1.0** with the web app in a follow-up.

---

## 10. Open decisions / risks

| # | Decision | Status |
|---|----------|--------|
| 1 | Django optional extra vs hard dependency | **Recommended: optional extra** (`[catalog]`) — confirm |
| 2 | Task backend for production | Open — young packages; verify SQLite support when integrating; Postgres removes the constraint |
| 3 | One parquet file per spectrum vs hive-partitioned long tables | Start with per-file; revisit at 10⁵+ spectra |
| 4 | SQLite vs Postgres start | **SQLite** (Django default, single-file, fine for 1 writer + readers) |
| 5 | Peak ratio storage (view vs table) | Views first |
| 6 | DuckDB as required or optional dependency | Optional, used by `exports/` and analysis only |

Known risks: young Django task backends; SQLite writer contention with many
workers (mitigated by WAL + short transactions + idempotent tasks); keeping
`dev-081`'s rewritten history out of the v2 line (start v2 from `dev-081`
content, not its git history).
