# raman-fitting v2 — Architecture Blueprint

Status: draft 2.1, revised after design review (29 November 2026)
Companion document: [interchange-eln.md](interchange-eln.md) — RO-Crate / ELN
interchange (eLabFTW, Chemotion)
Context: PR #28 (`dev-081`) restructured the package but is unfinished. This blueprint
defines the target design for a modern 1.0: a general-purpose framework for
reproducible non-linear fitting of spectra, with Raman peak fitting as the first
engine and a Django-app-style structure, a relational catalog (SQLite), a columnar
array store (Parquet), a CLI now, and a web app with background fitting tasks later.

**Revision 2 changes** (from the review): product scope broadened to a general
fitting framework with engines as plugins; attrs/cattrs replace pydantic for domain
specs; recipe-based dataset identity with parent tracking; integer primary keys with
unique hash columns; ports-and-adapters layering enforced by import-linter; atomic
run claiming; batched Parquet layout; metrics folded into `FitRun`; peak ratios as a
domain function driven by a ratio spec. See §13 for the change log.

---

## 1. Goals and non-goals

**Goals**

- A general, modern framework for reproducible non-linear fitting of spectra.
  Raman peak fitting is engine #1 (plugin). Electrochemical impedance
  spectroscopy (EIS) via impedance.py is engine #2, which tests whether the
  plugin contract is really general.
- Every fit result traces back to the exact input datasets, preprocessing
  pipeline, model specification and engine that produced it.
- Sample/measurement metadata and fit metadata in a relational catalog
  (SQLite via the Django ORM; Postgres later by settings change).
- Spectra and fitted curves as columnar data (Parquet), queried with Polars and
  optionally DuckDB. Neither is ever the system of record.
- A CLI now; a web app with background fitting tasks later, calling the same
  service functions.
- The scientific core stays installable and usable **without** Django.

**Non-goals (for 1.0)**

- Multi-user, multi-tenant hosting (Postgres migration is a settings change later).
- Live instrument acquisition / streaming.
- A shared solver layer (lmfit-based and scipy-based engines are both just
  engines; introduce a `Solver` abstraction only when a native engine needs it).
- Entry-point plugin discovery for third parties (explicit settings list first;
  revisit only if external plugins actually appear).

## 2. Starting point and branch policy

- The package today indexes data files, parses sample ID and position from
  filenames, averages positions per sample, preprocesses, fits peak models with
  lmfit and exports plots and Excel files. MIT licensed.
- PR #28 (`dev-081`) is a large unfinished refactor: src-layout with `config/`,
  `imports/`, `models/`, `processing/`, `delegators/`, `exports/` and a Typer
  CLI; a mix of pydantic and attrs; `delegators/` mixing orchestration, result
  models and wiring; tablib as the index/persistence layer; a spectrum hash
  built by joining floats into a string. **Strengths worth keeping:** the file
  parsers and the processing functions are already well factored.
- **Branch policy:** tag `main` as the legacy line; start v2 from the *content*
  of `dev-081`, not its git history (it has no merge-base with `main`).

## 3. Decisions and positions

| Topic | Position | Status |
| --- | --- | --- |
| Product scope | General-purpose framework; Raman is plugin #1 | Decided |
| Catalog database | SQLite via Django ORM; Postgres later by settings change | Decided |
| Array storage | Parquet, immutable and append-only, batched files | Recommended |
| Query layer | DuckDB and Polars, optional, never the system of record | Recommended |
| Data classes | attrs and cattrs (not pydantic) | Decided |
| Web app | Django 6, background work via the tasks framework | Decided (later phase) |
| Engines | lmfit-based and scipy-based both supported, as plugins | Decided |
| First EIS engine | impedance.py behind a tight pin | Decided |
| External code | Depend through adapters; vendor selectively (readers only) | Decided |
| Plugin registration | Explicit list in settings, like `INSTALLED_APPS` | Recommended |
| Django optional or required | Optional extra (`[catalog]`); compute core without Django | Decided |
| Python floor | 3.12 (Django 6 requirement) | Decided |
| Parquet layout | Batched dataset files by kind and date | Decided |
| Engine version in run identity | Recorded on every run, not hashed | Decided |
| Engine isolation | Separate environment/subprocess when dependency pins conflict | Decided |
| Processed datasets and fitted curves | Stored (accepted file-count cost) | Decided |
| Retry policy for `failed` runs | New run hash (new options hash) | Decided |
| ELN interchange | RO-Crate/.eln export first, import later and narrow; eLabFTW primary, Chemotion after a spike; see [interchange-eln.md](interchange-eln.md) | Recommended |
| Semantic profiles | Consume user-attached SHACL profiles (e.g. from shacl-graph-editor); no authoring/hosting; pyshacl in the interchange extra only | Decided |
| NOMAD compatibility | NOMAD Central is the external platform target: generic .eln import first, Metainfo plugin later (phase 4+); see [interchange-eln.md](interchange-eln.md) §16 | Decided (target), spike needed |
| Person identity | Identifier list (ORCID primary, eduID/EduPersonUniqueID, ROR, ELN-local ids); see [interchange-eln.md](interchange-eln.md) §17 | Decided |

## 4. Architecture

Adapters implement protocols defined by the domain, so dependencies point
inward. Enforce this mechanically with **import-linter contracts** (core and
domain must not import Django; only `catalog/` touches the ORM; only
`arraystore/` touches Parquet).

```
interfaces   cli/   web/ (Django project, later)
services     fitting/  exports/  analysis (DuckDB)
domain       samples/  datasets/  processing/  specs  engines/ (protocol + registry)
core         types, hashing, config, cattrs converter, errors
adapters     catalog/ (Django ORM, SQLite)   arraystore/ (Parquet)   plugins/*
             interchange/ (RO-Crate / .eln, outermost; see companion doc)
```

Package layout:

```
src/<framework>/
  core/          # shared types, hashing, attrs config, cattrs converter, errors
  datasets/      # Dataset domain object, kinds, parents, repository protocols
  samples/       # sample/measurement domain, filename parsing (from dev-081)
  processing/    # pipeline steps (tagged union), registry, PipelineSpec
  specs/         # PeakSpec, ParamSpec, ModelSpec, ratio spec; hashing
  engines/       # FitEngine protocol, EngineConfig, registry
  fitting/       # run services (run_fit, run_batch), orchestration
  exports/       # plots, Excel/CSV/Parquet export, reports; built from queries
  interchange/   # RO-Crate / .eln export+import adapter (see docs/interchange-eln.md)
    rocrate/     #   mapping.py (declarative), writer.py, reader.py (later),
                 #   profiles.py, validate.py
  catalog/       # Django app: models, migrations, admin, repositories
  arraystore/    # Parquet writer/reader, layout resolution, DuckDB helpers
  cli/           # Typer app
  web/           # Django project, later: settings, views, templates, tasks.py
  plugins/
    raman/           # engine #1: lmfit peak models
    eis_impedance/   # engine #2: adapter around impedance.py
```

A plugin app mirrors a Django app: `config.py` (the `EngineConfig`), `readers.py`,
`specs.py` (not `models.py`, to avoid clashing with Django models), `engine.py`,
`pipelines.py`, `defaults/`, and an optional `web/` for templates and forms.

The CLI and the web app call the same service functions (for example
`fitting.services.run_fit`). A web task is a thin wrapper around a service.

Mapping from `dev-081`:

| dev-081 module | v2 home |
| --- | --- |
| `imports/spectrum/fileparsers/*` | `plugins/raman/readers.py` (keep as-is, well factored) |
| `imports/samples/`, `imports/files/` | `samples/` |
| `imports/files/index/*` + `utils/loaders.py`, `utils/writers.py` (tablib) | deleted; replaced by `catalog/` |
| `processing/*` | `processing/` (steps become typed pipeline stages) |
| `models/deconvolution/*` (BasePeak, BaseLMFitModel) | `specs/` + `plugins/raman/` (classes → data specs) |
| `models/fit_models.py`, `post_deconvolution/*` | `fitting/`, `plugins/raman/` |
| `delegators/*` | deleted; orchestration moves to `fitting/services.py` and `cli/` |
| `exports/*` | `exports/` (rebuilt on queries) |
| `interfaces/typer_*` | `cli/` |

## 5. Data and storage

### 5.1 Identity and hashing

- **Raw dataset id:** hash of the source file bytes.
- **Derived dataset id:** hash of (parent dataset ids, pipeline hash). Identity
  comes from the *recipe*, not the output bytes, so a numpy or scipy upgrade
  that flips a last bit does not create duplicate datasets. Store an **array
  checksum** separately for integrity.
- **Run hash:** hash of (input dataset ids, model spec hash, options hash
  including weighting, engine name).
- **Engine version:** recorded on every run, not part of the hash (settled, §12).
- **Spec hashes** use canonical JSON via cattrs: fully unstructured (no
  omit-if-default, which would change old hashes when defaults change), sorted
  keys, a schema version and the type name in the payload, and
  `converter=float` on numeric fields so `1` and `1.0` hash identically.

### 5.2 Catalog (Django models on SQLite)

Use **integer primary keys with a unique hash column**. String primary keys
bloat every foreign key, and the parameter table will be by far the largest.

| Table | Notes |
| --- | --- |
| Sample | sample id, group, notes |
| Measurement | technique, sample, position, file record |
| FileRecord | content hash, path **relative to a data root** (never absolute) |
| Dataset | hash, kind, parents (many-to-many), recipe hash, array checksum, point count; kinds such as raw, processed, averaged |
| PipelineSpec | name, version, steps JSON, hash |
| ModelSpec | engine, name, version, spec JSON, hash |
| FitRun | run hash, engine, engine version, status, options JSON, metric columns (chi², reduced chi², AIC, BIC, nfev), diagnostics JSON, library versions, timestamps, created-by person, description, notes |
| FitRunInput | run, dataset, order, role (a run can take several datasets) |
| FitParameter | run, optional dataset, scope (global or local), component, name, value, stderr, **init value, min, max, vary, expr, unit** |
| Project | uuid, name, description, keywords, license (SPDX id or URL), publisher/organization, optional funding, optional semantic_profile (user-attached SHACL profile) — crate root and license for ELN export |
| Person | uuid, name, identifiers (list: ORCID primary, eduID/EduPersonUniqueID, ROR, ELN-local ids), optional contact; roles as creator/operator/agent |
| Instrument | uuid, name, manufacturer, model, serial number, optional persistent identifier, technique |
| ExternalReference | system (elabftw, chemotion, other), instance base URL, entity type, external id, URL, direction (exported/imported), crate sha256, timestamp, local entity — enables idempotent re-export and origin tracking |

Additional metadata: `Measurement` gains uuid, operator, time-zone-aware
acquired-at and technique-specific **acquisition settings (JSON)** — Raman:
laser wavelength/power, grating, objective, integration time, accumulations;
EIS: frequency range, amplitude, DC bias, cell/electrode setup, temperature —
validated per technique by the plugin. `Sample` gains uuid, description,
material/composition, supplier/batch, preparation notes, keywords and optional
chemical identifiers (InChI, SMILES, CAS). `FileRecord` gains media type and
size. `Dataset` gains per-column unit strings (optional unit URI).

Metadata is collected at ingest: readers extract instrument-file headers, a TOML
sidecar next to the data files (or CLI options) supplies the rest, and projects
can set shared defaults. All timestamps are ISO 8601 with a time zone; units are
strings with optional standard unit URIs. See [interchange-eln.md](interchange-eln.md)
§4 for the full rationale and §10 for the personal-data rules.

Notes:

- **Averaged spectra are first-class derived datasets with several parents.**
  The original package averages positions per sample, and that average is
  usually what gets fitted. A run's inputs are a list (`FitRunInput`), not a
  single spectrum reference.
- Fit metrics are folded into `FitRun` (one row per run). Parameters stay
  separate because there are many per run.
- lmfit result objects are never pickled. Parameters, metrics and versions are
  stored relationally; curves go to the array store.
- **Peak ratios (D/G and so on) are computed by a domain function**, ideally
  driven by a small ratio spec, and exported or stored with that spec's hash.
  SQL views would duplicate the logic, and Django does not manage views
  natively.

### 5.3 Array store (Parquet)

- Tidy long format; DuckDB and Polars pivot on demand.
- **`ArrayStore` resolves an id to a location. The catalog does not store
  paths**, so the physical layout can change in one place.
- **Batched dataset files by kind and date** — one directory per run scales
  with spectra × regions × models and reaches very large file counts early.
- Fitted curves and processed datasets are recomputable; treat them as an
  **optional cache** unless a hard reproducibility guarantee for them is
  wanted. Raw spectra in Parquet duplicate the original files; treat that as a
  cache too.

```python
class ArrayStore(Protocol):
    def resolve(self, dataset_id: str) -> Path: ...
    def write(self, dataset_id: str, df: pl.DataFrame, kind: DatasetKind) -> Path: ...
    def read(self, dataset_id: str) -> pl.DataFrame: ...
```

### 5.4 Run lifecycle (idempotency under at-least-once tasks)

1. **Claim the run** with an atomic get-or-create on the unique run hash and a
   status transition (not just "check if it exists").
2. Compute.
3. Write Parquet to a temp file and **rename it atomically**.
4. Write parameters and metrics, and mark the run `success` **last**, so
   success implies the data exists.
5. A retry of a `failed` run hash produces a **new run hash** (new options
   hash); the failed row is kept as history, never overwritten (§12).

This is what makes at-least-once task execution safe: a second execution of the
same run hash claims-or-joins instead of duplicating work.

## 6. Domain design

- **Specs are frozen attrs classes** (`PeakSpec`, `ParamSpec`, `ModelSpec`,
  `PipelineSpec`) with attrs validators. cattrs does JSON and TOML
  (de)serialization and is strict by default, which suits hashed specs.
- **Pipeline steps are a tagged union of typed step classes**, not a name plus
  a dictionary. Two kinds of steps: *transform* (despike, window, baseline,
  normalize, filter) and *validate* (for example a Kramers-Kronig check),
  where a validate step stores a report on the run instead of producing a
  dataset.
- **Region splitting is the output of a window step**, so there is one
  definition of region (replaces `models/splitter.py`).
- **Settings** come from a small attrs config structured by cattrs from
  defaults, then a TOML file, then environment variables (replaces
  pydantic-settings).
- **Classes holding a DataFrame** use `eq=False` and are identified by their id.
- **Django models stay separate from domain classes.** Repositories convert
  between them; domain code never imports Django.
- **Orchestration** that lived in `delegators/` moves into explicit services
  plus thin CLI argument handling.

## 7. The engine and plugin framework

Unify the **job and result envelope**, not the model languages. Candidate EIS
packages share almost nothing at the API level.

```python
@define(frozen=True)
class EngineConfig:
    name: str                          # e.g. "eis.impedance_py"
    version: str
    dataset_kinds: tuple[DatasetKind, ...]
    model_spec: type                   # attrs class, opaque to the core
    adapter: type["FitEngine"]
    citation: str | None = None

class FitEngine(Protocol):
    def validate(self, model, datasets) -> list[Issue]: ...
    def fit(self, datasets: Sequence[Dataset], model, options: Mapping) -> FitOutcome: ...
    def predict(self, model, params, x) -> Dataset: ...
```

- **Registration** is an explicit list in settings, like `INSTALLED_APPS`.
  Entry-point discovery can come later, if ever.
- **DatasetKind** declares column names, units and a default plot type
  (XY, Nyquist, Bode), so generic UI views work without engine-specific code.
- **FitOutcome** carries parameters, metrics, curves, diagnostics and warnings
  in one normalized shape.
- **Normalization:** parameters use one `ParamValue` shape; where an engine
  gives only a covariance matrix, stderr is the square root of its diagonal.
- **Common metrics are computed in the core** from observed values, fitted
  values and the number of free parameters, so they are comparable across
  engines. Engine-native extras go in diagnostics.
- **Weighting is explicit** in the run options and recorded. For complex
  impedance, define the residual convention (stacked real and imaginary parts)
  once.
- **Citations:** each plugin declares a citation string, shown in exports and
  the UI.
- **Dependencies:** each plugin is an optional extra. If an engine's pins
  conflict, the adapter can later run it in a subprocess or separate
  environment, since the contract passes plain data.

## 8. EIS: impedance.py first

**Why impedance.py:** latest PyPI release 1.7.1; small code base (wheel ≈ 48 kB);
MIT licensed; importers for many instrument vendors; custom circuit elements via a
decorator; basinhopping global optimization; fitting built on
`scipy.optimize.curve_fit`; other projects (nleis.py) build on it.

**Caveat:** function signatures are stable, but numbers have changed between
versions (a TLMQ equation change, a Randles circuit bug fix, an earlier breaking
change to the Gerischer element). For a reproducibility-focused framework, silent
numerical drift is the real risk.

**Depend, vendor, or hybrid:** **depend** on it behind an adapter with a tight
range (for example `>=1.7,<1.8`). Vendoring would mean inheriting maintenance,
missing upstream fixes, diverging from nleis.py and carrying MIT notice
obligations. The adapter is the only module that imports it, so replacing or
vendoring later is contained. **Good vendoring candidates** are stable, pure
functions with no numerical policy — mainly the file readers. A native EIS engine
validated by differential tests against impedance.py is a later option if needed.

**Adapter sketch** (to confirm against its documentation): the EIS spec holds a
circuit string, initial values, bounds, fixed values and fit options plus
weighting. The adapter builds a fresh estimator per run, converts fitted
parameters and confidence estimates to the normalized shape, and computes fitted
curves and residuals itself.

**Deferred engines:**

- *EISFitpython* fits several spectra at once against one chi-square cost
  function with global and local parameters. No other engine offers that, and it
  is a small project, so pin versions. The contract already allows it (several
  input datasets, parameter scope); a stub test is enough for now.
- *PyEIS* is lmfit-based with 26 built-in circuits and Kramers-Kronig
  validation, but it is notebook-oriented and its declared dependency lower
  bounds are old, so test compatibility with current numpy and pandas before
  committing.

Licenses: MIT for impedance.py and EISFitpython, Apache-2.0 for PyEIS. All are
compatible with calling them as dependencies; keep notices if code is copied.

## 9. Web layer and background tasks

- Django **project** in `web/` (settings, urls, templates) plus `tasks.py` in
  the relevant apps. The `catalog/` app is independent of the project so the
  CLI can mount it.
- **Admin first:** free browsing of samples, datasets, runs and parameters —
  an early, cheap win before custom views. Later, generic views are driven by
  `DatasetKind` (plot types), so no engine-specific views.
- **Tasks (Django 6 tasks framework):**
  - Django 6.0 ships only `ImmediateBackend` and `DummyBackend` (dev/test).
    Production needs a third-party backend and a separate worker process.
  - SQLite lacks `SELECT … FOR UPDATE SKIP LOCKED`. One backend documents a
    compare-and-set fallback that works on SQLite; another lists only
    PostgreSQL and MySQL. These packages are young — verify at integration
    time.
  - Fits are CPU-bound: run several worker processes with concurrency 1 rather
    than relying on a thread pool.
  - Tasks must be idempotent, which the run lifecycle (§5.4) provides.
- **SQLite operations:** WAL mode, a generous busy timeout via Django's
  `OPTIONS`/pragmas, short write transactions, and workers that compute first
  and write once. Move to Postgres when concurrency demands it.
- **Python floor:** Django 6.0 needs Python 3.12+, while the package currently
  allows 3.11. The floor is raised to 3.12 (settled, §12).

## 10. Testing strategy

- **Characterization tests first** on the bundled example data, with tolerances
  that allow cross-platform float differences. Golden fit parameters are the
  safety net for the migration.
- Unit tests per app mirroring the layout; reuse the existing parser tests.
- Repository tests against file-based SQLite and a temporary Parquet directory;
  migration tests.
- **Idempotency:** run the same fit twice, assert one run row; simulate a
  worker dying mid-run.
- **Hash stability:** round trip through unstructure and structure, and across
  reruns.
- **Contract tests** for every adapter against golden results, plus a scheduled
  run against the newest upstream release to catch numerical drift.
- **Import-linter check** that core and domain never import Django.
- **Interchange (see [interchange-eln.md](interchange-eln.md) §8):** golden
  crates per profile; re-exporting the same project yields an identical crate
  apart from timestamps; official RO-Crate validators and ELN specification
  rules run in CI; import smoke tests against containerized eLabFTW at each
  pinned version (nightly, optional), and Chemotion when feasible.

## 11. Way forward

| Phase | Work | Exit gate |
| --- | --- | --- |
| 0. Decide and freeze | Settle the open decisions; tag `main` as legacy; start v2 from `dev-081` content; characterization tests on the bundled example data | Golden fit parameters recorded, tolerances set |
| 1. Core with Raman as engine #1 | Core types, cattrs converter, hashing, sample and filename parsing, readers, processing pipeline, `ModelSpec` and lmfit builder, `FitOutcome` | New code reproduces the golden results |
| 2. Persistence | Array store, catalog app with migrations and admin, repository protocols, run lifecycle | Idempotency and hash-stability tests pass |
| 3. Services, CLI, exports | `run_fit` and `run_batch`, exports built from queries, deprecation shim for old imports | Release 0.9 |
| 3b. ELN interchange | Catalog metadata additions (Project, Person, Instrument, ExternalReference — migrate early, in phase 2), RO-Crate/.eln exporter with profiles, SHACL validation of exports (user-attached profiles + baseline CI shapes), golden-crate tests | Export passes RO-Crate + ELN validation and imports into a pinned eLabFTW version; NOMAD Central generic .eln import verified by spike (see [interchange-eln.md](interchange-eln.md) §12, §16) |
| 4. EIS plugin | EIS dataset kind, readers, spec classes, impedance.py adapter, golden tests, CI job against the latest release | Contract holds without changes to the core |
| 5. Web | Django project, admin first, tasks with a verified backend, generic views driven by dataset kind; narrow .eln importer optional here | Fits run from the browser with idempotent retries |
| 6. 1.0 and more engines | EISFitpython (global-local), PyEIS if compatible, entry-point discovery if wanted | Public release |

**Avoid designing the abstraction from one example:** finish phase 1 against the
contract, then let phase 4 (EIS) test it before generalizing the UI. The
**Chemotion spike** ([interchange-eln.md](interchange-eln.md) §7) runs during
phase 0 or 1, because its outcome (import accepted / native profile / manual
attach) changes the interchange design.

## 12. Decisions (settled) and risks

All formerly open decisions are settled as of this revision:

1. **Django is an optional extra** (`raman-fitting[catalog]`); the compute core
   installs without Django. The CLI bootstraps `django.setup()` lazily for
   catalog commands.
2. **The name stays `raman-fitting`.** Structuring engines under
   `plugins/raman` keeps a later split into a broader framework a file move,
   not a redesign.
3. **Engine version is recorded on every run, never hashed** into the run
   identity, so engine patch releases do not fork run hashes.
4. **SQLite first.** Postgres remains a settings change for later; the
   production task backend must still be verified for SQLite support at
   integration time (§9).
5. **Batched dataset files** by kind and date in the array store.
6. **Python floor is 3.12**, satisfying Django 6.0.
7. **Vendoring scope is readers only** (stable, pure functions without
   numerical policy); everything else stays a dependency behind the adapter.
8. **Engine isolation:** when a plugin's dependency pins conflict, run it in a
   separate environment or subprocess — the contract passes plain data, so this
   is contained.
9. **Processed datasets and fitted curves are stored**, not recomputed on
   read; the file-count cost is accepted, and batched files (decision 5)
   mitigate it.
10. **Retries of `failed` runs use a new run hash** (new options hash); failed
    rows are retained as history.

Remaining verification items (not decisions): production task backend SQLite
support, and numerical-drift monitoring for third-party engines. The ELN
interchange open decisions (export unit, entity types for instrument/sample,
Chemotion route, RO-Crate version, raw-data inclusion, personal-data defaults,
ro-crate-py vs own writer, API push) are tracked in
[interchange-eln.md](interchange-eln.md) §11.

Known risks: the contents of PR #28 are unverified from the review side (this
blueprint's `dev-081` assessment is firsthand from a repository clone); young
Django task backends; SQLite writer contention with many workers; numerical
drift in third-party engines; premature generalization of the plugin contract;
scope creep beyond Raman and one EIS engine; ELN interchange differences
(what ELNs display, changing eLabFTW export formats, unknown Chemotion import
support) and metadata-entry burden on users (mitigated by sidecars, defaults
and header extraction) — see [interchange-eln.md](interchange-eln.md) §11.

## 13. Change log from draft 1

| # | Draft 1 | Draft 2 |
| --- | --- | --- |
| 1 | Spectrum has one measurement; averaged spectra had no home | Derived datasets with several parents; run inputs are a list (`FitRunInput`) |
| 2 | Spectrum id hashed output array bytes | Recipe-based identity plus a separate array checksum |
| 3 | Layer diagram contradicted the persistence rules | Redrawn as ports and adapters; enforced with import-linter |
| 4 | Idempotency by "check if it exists" | Atomic claim, temp-file rename, success written last |
| 5 | Absolute paths stored in the catalog | Relative paths or ids resolved by the array store |
| 6 | String primary keys | Integer keys with a unique hash column |
| 7 | Two persistence modes (sidecar versus catalog) | Pure library API without Django; persistence only through the catalog |
| 8 | Peak ratios as SQL views | Domain function driven by a ratio spec |
| 9 | Separate FitMetric table; no init value/expr on parameters | Metrics folded into `FitRun`; parameters gained init value, expr, unit, scope |
| 10 | Pydantic specs and settings | attrs and cattrs equivalents |
| 11 | Spectra only | Datasets with declared kinds; engines as plugins |

Revision 2.1 additionally settled all ten formerly open decisions (§12):
Django as an optional extra, name stays `raman-fitting`, engine version recorded
not hashed, SQLite first, batched Parquet files, Python 3.12 floor, readers-only
vendoring, separate-environment engine isolation, processed datasets and fitted
curves stored, and new run hashes for retries of failed runs.

Revision 2.2 adds the ELN interchange companion document
([interchange-eln.md](interchange-eln.md)): RO-Crate/.eln export as an outer
adapter, catalog additions (Project, Person, Instrument, ExternalReference,
acquisition settings, uuids), export-first/narrow-import strategy targeting
eLabFTW first with a Chemotion spike, and phase 3b for the exporter.

Revision 2.3 settles three more decisions via the companion (§15–§17):
semantic application profiles are **consumed, not authored** (users attach
SHACL profiles, e.g. from shacl-graph-editor; pyshacl validates exports in the
interchange extra only); **NOMAD Central** is the external platform target
(generic .eln import first, Metainfo plugin in phase 4+); and `Person` carries
an **identifier list** (ORCID primary, eduID/EduPersonUniqueID via NFDI AAI,
ROR, ELN-local ids).
