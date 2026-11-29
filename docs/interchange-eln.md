# RO-Crate and ELN interchange for the fitting framework

*Companion to the architecture blueprint (draft 2). Draft 1, 29 November 2026. Covers only the interchange part: which metadata to collect, how it maps onto RO-Crate and the ELN file format, and where it fits in the blueprint. Target systems: eLabFTW and Chemotion.*

## 1. Purpose, scope and what compatible means

**Purpose.** Collect enough metadata in the catalog now that fit results, with their context and provenance, can later be exchanged with electronic lab notebooks (ELNs) as RO-Crate packages.

**In scope**

- The metadata the catalog must hold (additions to blueprint section 5.2).
- The mapping onto RO-Crate and the .eln file format.
- Export first, import later and narrow.
- eLabFTW as the primary target; Chemotion as a target that needs verification first.
- Testing and placement in the blueprint phases.

**Out of scope:** storing JSON-LD or RDF internally, live synchronization with an ELN, inventing a new ontology, ELN-specific user interfaces.

**Levels of compatibility.** We should be explicit about which level we promise:

1. **Valid:** the package is a valid RO-Crate and .eln file that validators accept.
2. **Importable:** the target ELN imports it without errors and keeps the files and basic metadata.
3. **Useful:** key results are readable inside the ELN (summary text, tables, plots).
4. **Round-trip:** importing the package again recreates catalog entities (later, limited).

Proposed promise: levels 1 and 2 for eLabFTW, level 3 as best effort, level 4 only for metadata and files. For Chemotion nothing is promised until the verification spike in section 7 is done.

## 2. What the target systems accept

### 2.1 The ELN file format

- An .eln archive is a ZIP file (media type application/vnd.eln+zip) containing a single root folder that is an RO-Crate. The format is specified by the ELN Consortium, is MIT licensed and follows RO-Crate 1.1 or later. The root may also hold an optional signature file, ro-crate-metadata.json.minisig.
- The metadata descriptor is a CreativeWork about the root dataset, conforming to RO-Crate, and it should carry an sdPublisher property that names the software that wrote the file.
- The root dataset (./) is a Dataset whose hasPart lists the entries, one Dataset per experiment or entry. An entry lists its files in its own hasPart.
- **A Dataset must not contain other Datasets in its hasPart.** Related entries are referenced instead, and they must also be listed in the root hasPart if they are meant to be imported.
- File entities carry a name, encodingFormat, contentSize (a string holding the byte count) and sha256.
- Comments and persons are separate entities.

### 2.2 eLabFTW

- It exports an ELN Archive (JSON-LD exchange format) and imports .eln and .csv files only. Imported entries are assigned to the importing user as creator.
- Its exports declare the RO-Crate 1.1 context. The structure has changed between versions (published example exports exist for versions before 5.0.4, for 5.0.4 and for 5.1.15), so test fixtures must be pinned per eLabFTW version.
- Not everything is exported: according to the RSpace importer documentation, compounds and users added as extra fields are not included.
- Third-party importers (for example NOMAD) map tool-specific fields into a JSON extras section, keep files with their checksums, and keep comments.
- **Expectation, unverified:** an eLabFTW entry will keep name, description, files, comments and extra fields. Richer graph entities such as our run provenance may be ignored on import. We therefore must not depend on them being displayed.
- eLabFTW also has a REST API. We have not looked at it; direct push is a possible later alternative to file exchange.

### 2.3 Chemotion

What we found:

- Chemotion is an ELN plus a repository, and the reference ELN of NFDI4Chem. It has a REST API, uses the CHMO and RXNO controlled vocabularies, and collections can be exported and re-imported between Chemotion instances.
- The repository describes its data with schema.org-based metadata and covers analytical data including Raman spectroscopy.
- NOMAD ships a parser for a Chemotion .eln export whose main file is an export.json file. This suggests Chemotion's export has a structure of its own beyond the generic ELN graph.

What we have **not** verified (do not promise before testing):

- Whether Chemotion imports third-party .eln or RO-Crate packages at all.
- How its analyses and datasets map onto what we export.
- Which dataset types it accepts for Raman and impedance data.

### 2.4 Other consumers

A package that follows the .eln specification also reaches other tools: NOMAD (generic .eln import), RSpace, Kadi4Mat, PASTA-ELN, LabCollector and the NovaCrate editor all read or write the format. That is a reason to follow the specification closely and keep target quirks in profiles (section 5.5).

## 3. Design principles

1. **Interchange is an outer adapter.** The catalog stays relational and nothing is stored as JSON-LD at rest.
2. **The mapping is declarative data** (attrs classes), tested with golden crates.
3. **Tables are files.** Parameters and fitted curves go into CSV files that humans and ELNs can read, optionally with Parquet beside them. Never one graph entity per parameter row.
4. **Belt and braces.** Put a human-readable summary in the entry description and attach a PDF or CSV report, because an ELN may ignore graph entities it does not understand. Also include the provenance graph for tools that do understand it.
5. **Stable identifiers everywhere** (UUIDs and content hashes), so that re-exporting is idempotent.
6. **Promise only what is validated** against real instances.
7. **Imports are untrusted input** (section 6).

## 4. Metadata to collect

These are the additions to the catalog. Most are nullable at first; the real work is collecting them at ingest.

| Entity | Fields to add | Used for |
| --- | --- | --- |
| Project | uuid, name, description, keywords, license (SPDX id or URL), publisher or organization name, optional funding | Crate root, license, citation |
| Person | uuid, name, ORCID (optional), affiliation (optional ROR id), optional contact; roles as creator, operator or agent | Author and agent entities |
| Instrument | uuid, name, manufacturer, model, serial number, optional persistent identifier, technique | Equipment description |
| Sample | uuid, name, description, material or composition, supplier or batch, preparation notes, keywords, optional chemical identifiers (InChI, SMILES, CAS) | Sample description; Chemotion mapping |
| Measurement | uuid, technique, sample, position, instrument, operator, acquired-at (time zone aware), acquisition settings (JSON), notes | Context for the raw data |
| FileRecord | sha256, path relative to a data root, media type, size | File entities |
| Dataset | kind, unit string per column (optional unit URI), parents | Table descriptions |
| FitRun | created-by person, description, notes (plus status, timestamps, engine, options, library versions already planned) | Run provenance |
| Engine or software | name, version, license, URL, citation, optional identifier | Software entities and citation |
| ExternalReference | system (elabftw, chemotion, other), instance base URL, entity type, external id, URL, direction (exported or imported), crate sha256, timestamp, local entity | Round trip, idempotent re-export, origin tracking |

**Acquisition settings** are technique specific. For Raman: laser wavelength and power, grating, objective, integration time, accumulations. For EIS: frequency range, amplitude, DC bias, cell and electrode setup, temperature. They stay as JSON on the measurement, validated per technique by the plugin.

**How the metadata gets collected**

- Readers extract what instrument file headers already contain.
- A metadata sidecar file (TOML) next to the data files, or CLI options, supplies the rest, including person, instrument, sample description and license.
- Defaults can be set per project, so users enter shared fields once.

**Rules**

- All timestamps are ISO 8601 with a time zone.
- Personal data (names, ORCID, contact details) is exported only when the export profile enables it.
- Units are stored as strings now, with an optional standard unit URI for export.

## 5. Mapping onto RO-Crate and the .eln format

### 5.1 Export unit

One ELN entry is one analysis: a fit run, or a batch of runs for one sample set. It is exported as a Dataset. A project export is the root with many entries. Because Datasets cannot nest, entries are flat and relationships are expressed by reference.

### 5.2 Package layout

```
<project>-export.eln          (ZIP with one root folder)
  ro-crate-metadata.json
  <date> - <sample> fit run <short id>/
    summary.pdf               human-readable report
    fit-parameters.csv
    fitted-curves.csv
    input-spectra.csv         or the original raw files (option)
    model-spec.json
    pipeline-spec.json
    plots/*.png
```

Including the raw data files keeps the evidence inside the ELN, at the cost of size, so it is an export option.

### 5.3 Entity mapping

| Catalog | RO-Crate or .eln entity | Key properties |
| --- | --- | --- |
| Project | Root Dataset (./) | name, description, datePublished, license, creator, hasPart (entries) |
| Export bundle | Metadata descriptor (CreativeWork) | about, conformsTo (RO-Crate 1.1), dateCreated, sdPublisher (our framework as an Organization with name, URL, version) |
| Analysis (fit run or batch) | Entry Dataset | name, description (summary text), dateCreated, author, keywords, hasPart (files), mentions (the action) |
| Files | File | name, encodingFormat, contentSize as string, sha256, description |
| Run execution | CreateAction | instrument (the engine), object (inputs), result (outputs), agent, startTime, endTime, actionStatus |
| Engine | SoftwareApplication | name, softwareVersion, url, license, citation |
| Person | Person | name, identifier (ORCID URL), affiliation |
| Instrument | Entity of a type to be chosen (see below) | name, manufacturer, model, serial number |
| Sample | Entity of a type to be chosen (see below) | name, description, identifier, additional properties |
| Acquisition settings | List of PropertyValue entities | name, value, unit text |
| Notes | Comment (per the ELN specification) | text, author, date |
| Parameter rows | Not entities: the CSV file, plus headline values as PropertyValue and in the summary text | e.g. peak ratios, chi-square |

**Open modeling points:** schema.org has no general type for a laboratory instrument or for a materials sample, so the entity types for these two must be chosen and documented. Check what eLabFTW and Chemotion actually display before settling.

**Profiles declared:** the package conforms to the ELN file format (primary) and to the Process Run Crate profile for the CreateAction pattern. The baseline version is RO-Crate 1.1, which is what the tools we looked at use.

The RO-Crate specification asks for more on the root entity than the ELN specification's minimal example (name, description, datePublished and license); include all of them and check the exact requirement levels in the version we target.

### 5.4 Example (abridged, placeholders in angle brackets)

```json
{
  "@context": "https://w3id.org/ro/crate/1.1/context",
  "@graph": [
    {"@id": "ro-crate-metadata.json", "@type": "CreativeWork",
     "about": {"@id": "./"},
     "conformsTo": {"@id": "https://w3id.org/ro/crate/1.1"},
     "dateCreated": "<iso timestamp>",
     "sdPublisher": {"@id": "#framework"}},
    {"@id": "#framework", "@type": "Organization",
     "name": "<framework name>", "url": "<project url>"},
    {"@id": "./", "@type": "Dataset", "name": "<project>",
     "description": "<text>", "datePublished": "<iso date>",
     "license": {"@id": "<license url>"},
     "hasPart": [{"@id": "./<entry folder>/"}]},
    {"@id": "./<entry folder>/", "@type": "Dataset",
     "name": "<sample> fit run <short id>", "description": "<summary>",
     "author": {"@id": "#person-1"},
     "hasPart": [{"@id": "./<entry folder>/fit-parameters.csv"}],
     "mentions": {"@id": "#run-<short id>"}},
    {"@id": "./<entry folder>/fit-parameters.csv", "@type": "File",
     "name": "fit-parameters.csv", "encodingFormat": "text/csv",
     "contentSize": "<bytes as string>", "sha256": "<hash>"},
    {"@id": "#run-<short id>", "@type": "CreateAction",
     "instrument": {"@id": "#engine"}, "agent": {"@id": "#person-1"},
     "object": [{"@id": "<input file>"}],
     "result": [{"@id": "./<entry folder>/fit-parameters.csv"}],
     "startTime": "<iso>", "endTime": "<iso>"},
    {"@id": "#engine", "@type": "SoftwareApplication",
     "name": "<engine name>", "softwareVersion": "<version>"},
    {"@id": "#person-1", "@type": "Person", "name": "<name>",
     "identifier": "https://orcid.org/<id>"}
  ]
}
```

### 5.5 Target profiles

A small attrs class, `InterchangeProfile`, with presets such as `eln-generic`, `elabftw` and `chemotion`. It holds the options and quirks of each target, not the mapper:

- which files to include, and CSV only or CSV plus Parquet;
- whether to include the provenance graph and the raw data;
- the personal data policy;
- naming conventions and how acquisition settings are laid out as extra fields.

The mapper stays one piece of code; targets differ only through their profile.

## 6. Import (later, narrow)

- **Scope:** read an .eln package and create sample and measurement skeletons, file records and an ExternalReference. It does not recreate fits.
- **Keep the origin:** store the original ro-crate-metadata.json and link it to what was created. RSpace does the same with eLabFTW imports, so the source data can always be consulted.
- **Tool-specific fields** are kept as JSON extras and mapped onto sample fields through a user-editable mapping table, because ELNs differ in what they export.
- **Idempotent:** detect repeats through the ExternalReference and the crate hash.
- **Untrusted input:** treat every archive as hostile. Guard against path traversal in ZIP entries, enforce size and compression-ratio limits, allowlist file types, verify sha256 values against the metadata, never execute content, and parse the JSON-LD with limits.

## 7. Chemotion plan

Because Chemotion support is unverified, run a short spike early, since its result can change the design:

1. Stand up a Chemotion instance (or use a test instance), export a collection as .eln, and inspect the structure against what NOMAD's parser expects.
2. Try importing a spec-conformant .eln package of the kind eLabFTW produces, and record what happens.
3. Review the REST API for attaching files to analyses and datasets, and its authentication model.
4. Decide the mapping: our sample to a Chemotion sample; a fit run to an analysis with datasets; dataset kinds to CHMO terms for Raman and impedance data.
5. Choose the route from the outcome:
   - **A. Import is accepted:** ship the `chemotion` profile as the generic .eln plus small adjustments.
   - **B. Not accepted:** write a Chemotion-native export profile or a REST upload adapter.
   - **C. Neither is practical:** export the files and a report for manual attachment, and document it.

Publishing to the Chemotion repository is a separate, later target.

**Exit criterion:** a written decision with test fixtures.

## 8. Architecture placement and testing

- **Package:** `interchange/rocrate/` with `mapping.py` (declarative), `writer.py`, `reader.py` (later), `profiles.py` and `validate.py`. It depends on domain protocols and catalog repositories only. An import-linter contract keeps Django and RO-Crate details out of the domain.
- **Implementation:** either write the JSON-LD directly from attrs and cattrs classes, or use the ro-crate-py library. A 2023 issue reported that ro-crate-py had no helpers for profile-specific crates, so check its current state before choosing.
- **Validation:** run the official RO-Crate validators and the ELN specification rules in CI.
- **Tests**
  - Golden crates per profile.
  - Re-exporting the same project gives an identical crate apart from timestamps.
  - Import smoke tests against containerized eLabFTW at each pinned version (nightly, optional), and Chemotion when feasible.
  - Fixtures taken from real exports of every eLabFTW version we claim to support.

## 9. Where this lands in the blueprint

| Blueprint section | Change |
| --- | --- |
| 4. Architecture and layout | Add the `interchange` adapter as an outer layer next to catalog and arraystore |
| 5.2 Catalog | Add Person, Instrument, Project and ExternalReference; add uuids, license and acquisition settings |
| 6. Domain | Readers extract header metadata; metadata sidecar loader |
| 10. Testing | Golden crates, validators, ELN smoke tests |
| 11. Phases | Model additions in phase 2 (migrations are cheapest early); Chemotion spike during phase 0 or 1; exporter as phase 3b after services exist; importer optional in phase 5 or 6 |
| 12. Open decisions | Add the decisions in section 11 below |

## 10. Privacy, licensing and security

- Names, ORCID and contact details are personal data: export only when the profile enables it, and keep email out by default.
- Set a default license per project and let it be overridden per export, since ELN users will share the packages.
- Include each engine's citation so users cite the underlying software.
- Check that third-party data files allow redistribution before bundling them.
- Section 6 applies to every import path.

## 11. Open decisions and risks

| # | Decision | Notes |
| --- | --- | --- |
| 1 | Export unit: one run, one batch, or one sample | Proposed: one entry per analysis batch for a sample set |
| 2 | Entity types for instrument and sample | No standard type; choose, document, and check what the targets display |
| 3 | Chemotion route (A, B or C) | Unknown until the spike |
| 4 | RO-Crate version | 1.1 baseline; check whether the targets expect a newer one |
| 5 | Include raw data in packages by default | Evidence versus size |
| 6 | CSV only, or CSV plus Parquet | CSV for ELN readability, Parquet for fidelity |
| 7 | Personal data defaults | Proposed: omit unless enabled |
| 8 | ro-crate-py or our own writer | Check library maturity |
| 9 | Direct API push to eLabFTW as a second route | Not yet researched |
| 10 | Consume vs author application profiles | **Settled:** consume only; users attach SHACL profiles (e.g. via shacl-graph-editor); see §15 |
| 11 | Profile violations block export or only attach a report | Open — default proposal: warn and attach report, strict mode opt-in |
| 12 | NOMAD Central as external platform target | **Settled:** yes; generic .eln import first (tier 1), Metainfo plugin later (tier 2); see §16 |
| 13 | Person identity model | **Settled:** identifier list with ORCID primary, eduID/EduPersonUniqueID, ROR, ELN-local ids; see §17 |
| 14 | Whether NOMAD accepts eduID/NFDI AAI identities | Unknown until the spike (§16) |

**Risks:** ELNs differ in what they display; the eLabFTW export format has changed between versions; Chemotion support is unknown; the burden of metadata entry on users may reduce adoption (mitigated by sidecars, defaults and header extraction); scope creep beyond export; NOMAD generic import may discard graph entities (verify at the spike); user-attached SHACL profiles may expect properties we do not model (mitigation: the annotation map makes gaps explicit, and violations reports show exactly which).

## 12. Definition of done for the first milestone

- Catalog additions are migrated and covered by tests.
- A CLI command exports a package that passes the RO-Crate and ELN validations.
- The package imports into a pinned eLabFTW version with files, description and extra fields intact.
- The Chemotion spike is documented with a decision.
- Golden-crate tests run in CI.

## 13. Sources consulted

- ELN file format specification: github.com/TheELNConsortium/TheELNFileFormat (SPECIFICATION.md)
- RO-Crate ELN page: researchobject.org/ro-crate/eln
- About RO-Crate: researchobject.org/ro-crate/about\_ro\_crate
- Provenance Run Crate profile: w3id.org/ro/wfrun/provenance
- eLabFTW user guides (TU Graz) and the RSpace eLabFTW importer documentation
- NOMAD documentation: ELN import and parsers (Chemotion, eLabFTW)
- ELN Finder entries for Chemotion and other ELNs (ULB Darmstadt)
- Chemotion Knowledge Graph papers (arXiv 2509.01536)
- ro-crate-py issue tracker (profile helpers)

---

## 14. Addendum: verification of instrument-metadata availability (29 November 2026)

**Verified against the `dev-081` branch.** The assumption in §4 that "readers
extract what instrument file headers already contain" is **not met by the
current data formats**:

- The bundled fixtures (`src/raman_fitting/example_fixtures/testDW38C_pos*.txt`,
  `Si_spectrum01.txt`) are headerless two-column tab-separated numeric data; no
  header lines exist at all.
- The parser pipeline (`imports/spectrum/fileparsers/`) only handles column
  headers for data keys (`ramanshift`, `intensity`, `counts`, … — see
  `column_headers.py`) and explicitly supports headerless files
  (`reader.check_if_header_is_also_a_row_of_data`). Nothing parses instrument
  metadata: no laser wavelength/power, grating, objective, integration time,
  accumulations, operator or acquisition timestamp.
- The only metadata captured today is filename-derived (sample id, group,
  position — `sample_id_helpers.py`) and filesystem-derived (creation and
  modification times, file size — `imports/files/metadata.py`). File mtimes are
  an unreliable proxy for acquisition time.
- The repo's `examples/` directory contains only PNGs, not raw data.

**Consequences for the plan:**

- The TOML sidecar plus project defaults (§4) become the **primary** source of
  acquisition metadata, not a fallback; header extraction becomes a
  format-dependent bonus for instrument-native or headered exports
  (Renishaw/WITec/Horiba formats would each need their own reader plugin).
- Acquisition settings stay nullable in the catalog; export profiles must
  tolerate their absence.
- Characterization tests (blueprint phase 0) will need the golden metadata to
  come from a sidecar written for the fixtures, not from the files.

---

## 15. Semantic application profiles: consume, not author

**Position (settled):** the framework does not author, host or publish
application profiles. Researchers create profiles in existing tooling — for
example the [shacl-graph-editor](https://github.com/ULB-Darmstadt/shacl-graph-editor)
web UI from the AIMS context — and **attach an existing SHACL profile** to their
project. The framework's job is to integrate with and validate against such
profiles at export time.

**Mechanism:**

- `Project` gains a `semantic_profile` reference: a FileRecord (SHACL file,
  typically Turtle, plus sha256) or an external URL recorded in
  `ExternalReference`. Profiles are data, attached per project, never baked in.
- At export, the mapper builds the crate as usual; if a profile is attached and
  validation is enabled, **pyshacl** validates the emitted JSON-LD graph
  against the shapes and produces a violations report. Whether violations
  *block* the export or only attach a report is an open decision (§11).
- pyshacl is a dependency of the interchange extra only — the domain and the
  core never see SHACL or RDF (import-linter contract holds).

**Relationship to `InterchangeProfile` (§5.5):** two independent, composable
knobs. `InterchangeProfile` holds *target-system* quirks (`eln-generic`,
`elabftw`, `chemotion`); the semantic profile is a *user-supplied* validation
target. A single export can use both.

**Baseline shapes for CI:** the repo still ships a small SHACL shape set
generated from the field→property annotation map, used only to validate our own
golden crates in CI. These are internal QA artifacts, not a published profile,
and are deliberately kept in sync with the mapping so a published external
profile and our output cannot drift apart silently.

## 16. NOMAD Central as an interchange target

NOMAD (FAIRmat/NFDI) is the **realistic external platform target** for
published fit data, alongside ELNs. Two tiers, mirroring the ELN compatibility
levels (§1):

- **Tier 1 — generic .eln import into NOMAD Central** (goal for 0.9/1.0):
  spec-conformant packages should import through NOMAD's generic ELN support,
  keeping files, checksums and basic metadata. This is mostly covered by doing
  the ELN export correctly; the cost is a **verification spike**: upload a
  golden crate to NOMAD Central (test deployment, free account) and record what
  survives. Self-hosted Oasis containers are the fallback for CI/nightly tests.
- **Tier 2 — Metainfo-level compatibility** (later, phase 4+): a NOMAD custom
  schema (YAML) or plugin so entries appear as proper `Experiment`/`Measurement`
  records with technique-specific fields and parameters searchable in NOMAD.
  Only worth building once the EIS plugin exists and the dataset-kind model has
  been proven (blueprint §11).

Bookkeeping uses the existing `ExternalReference` table (system `nomad`,
direction, entry/upload ids, crate hash), exactly as for ELNs.

**To verify at the spike (do not promise before testing):** which metadata
survives NOMAD's generic .eln import; how authors/persons are attributed;
whether uploads can carry acquisition settings as extras; the API route for
programmatic upload as a later alternative to file exchange.

## 17. Identity and user metadata (ORCID, eduID, NFDI AAI)

User-level metadata must be representable because NOMAD Central attributes
uploads to user accounts and ELNs attribute entries to creators. The `Person`
model therefore moves from a single optional ORCID field to an **identifier
list**:

```
PersonIdentifier:
  scheme: orcid | eduperson_unique_id | eduid | ror | elabftw_user_id |
          nomad_user_id | other
  value: str
  label: str | None      # free-text, e.g. "institutional login"
```

- **ORCID is the primary scholarly identifier** — it maps directly to
  schema.org `identifier` in RO-Crate and is what NOMAD and most ELNs display.
- **NFDI AAI / eduID identifiers** (`eduperson_unique_id`, `eduid`) are stored
  as additional schemes. They matter for German research-infrastructure
  logins; whether NOMAD Central's login (Keycloak-based) accepts them, and
  whether they can be attached to NOMAD user records, is verified at the spike
  (§16). They are personal data: export only when the profile enables it (§10).
- **ROR ids** belong to affiliations (already on `Person.affiliation`).
- **ELN-local ids** (`elabftw_user_id`, `nomad_user_id`) record the mapping
  between our `Person` rows and external accounts; they are what makes
  attribution idempotent across systems, alongside `ExternalReference`.
- On ELN import, the importing user's ELN account becomes the creator (§2.2);
  our `Person` metadata is therefore best-effort attribution, not an identity
  system.

**Out of scope for 1.0:** federated login (OIDC via NFDI AAI) for the web app.
The identifier list keeps the data model ready for it without committing to it.
