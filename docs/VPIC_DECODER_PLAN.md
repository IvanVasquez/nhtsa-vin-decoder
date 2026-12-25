# NHTSA vPIC Offline Decoder Plan

Date: 2026-12-25
Status: Proposal for maintainer discussion
Related: PR #1 (`Refresh offline WMI database from NHTSA vPIC 2026-12`)

## Goal

Expand the offline decoder beyond WMI manufacturer/year lookup using the NHTSA vPIC
database, while keeping the default package small, the updates reproducible, and the
Java/Python/TypeScript implementations in sync.

The data source is the official NHTSA vPIC standalone database:
https://vpic.nhtsa.dot.gov/downloads/

The current `vPICList_lite_2026_12` PostgreSQL dump is the basis for the measurements
below. The `.bak` download is Microsoft SQL Server format; the PostgreSQL dump is much
easier to restore in a temporary Postgres container.

## Current state

- PR #1 refreshes the offline WMI map from NHTSA vPIC 2026-12:
  - 4,615 three-character WMI codes (3,176 from vPIC + 1,439 preserved previous entries).
  - Six-character vPIC WMIs are omitted: they are mostly trailers/motorcycles/LSV, not cars.
  - Python, Java and TypeScript WMI maps are updated; tests added.
- Existing offline manufacturer-specific decoders are hand-written Java classes:
  - `FordDecoder`, `GMDecoder`, `MercedesBenzDecoder`, `ToyotaDecoder`.
  - Python and TypeScript currently have WMI + year/region/country offline decoding only.
- `OfflineVINDecoder` calls a manufacturer decoder only for those four makes; everything else
  gets WMI/year/region/country data.

## What vPIC provides

From `vPICList_lite_2026_12` (PostgreSQL, schema `vpic`):

| Table / data | Rows |
|---|---:|
| `pattern` (VIN descriptor rules) | 1,690,007 |
| `vinschema` | 25,447 |
| `wmi_vinschema` | 41,959 |
| `wmi` (3-char and 6-char) | 13,074 |
| `wmi_make` | 14,287 |
| `make` | 12,469 |
| `model` | 32,645 |
| `wmiyearvalidchars` | 8.8 million |
| `element` (decoded fields) | 161 |

Useful fields for a generic offline decoder:
- Model (element 28)
- Model year (VIN position 10 + schema year range)
- Body class (5)
- Fuel type (24)
- Engine model (18)
- Displacement/cylinders (9, 11, 13)
- Doors, drive type, transmission, trim/series, plant (optional later)

## Size measurements

Popular-brand list (~60 names: Toyota/Lexus, Honda/Acura, Nissan/Infiniti, Mazda, Subaru,
Mitsubishi, Suzuki, Hyundai/Kia/Genesis, Ford/Lincoln, GM brands, Stellantis brands,
VW/Audi/BMW/Mercedes/Porsche, Volvo, Renault/Dacia, Peugeot/Citroën, Fiat/Alfa/Lancia,
SEAT/Skoda, Lada/GAZ/UAZ, Tesla, BYD/Geely/Chery/Great Wall/Haval/MG, Tata/Mahindra,
Isuzu, Daihatsu, discontinued US brands).

Selected fields, only three-character WMIs:

| Fields | Distinct rules | Raw key+attr text |
|---|---:|---:|
| Model only | 52,790 | 2.52 MB |
| + Body | 99,114 | 4.39 MB |
| + Fuel | 131,207 | 5.42 MB |
| + Engine model | 154,586 | 6.83 MB |
| + Displacement/cylinders | 237,177 | 10.27 MB |

Raw text is only `keys` + `attributeid`; JSON structure, schemas, dictionaries and
attribute names add more. As a rough guide:
- Plain JSON is typically ~1.5–2× the raw text.
- Compact binary/SQLite or gzipped data is much smaller (roughly 1–3 MB for the compact
  popular-brand sets).
- Generated Java code literals would be larger source than JSON and need chunked methods/
  classes due to JVM method and constant-pool limits.

Selected target brands (model/body/fuel/engine only):

| Brand | Rules | Raw key+attr text |
|---|---:|---:|
| Honda | 21,965 | 1.41 MB |
| Acura | 2,197 | 62 KB |
| BMW | 14,456 | 124 KB |
| Nissan | 4,152 | 86 KB |
| Infiniti | 3,164 | 67 KB |

Conclusion:
- Nissan/Infiniti is small and practical as a generated Java decoder.
- BMW is mostly many short rules.
- Honda/Acura is the largest of the initial target decoders.
- The 60-brand dataset is multi-MB uncompressed; it should be an optional pack or
  compressed/binary data, not embedded in the default package.

## Known vPIC data issues

vPIC is authoritative but not clean at the pattern level:
- Several pattern collisions/mistakes were observed while inspecting Sentra generations:
  - 1990 Sentra `GB2` reported as 2.0 SR20DE (B12 did not use SR20DE).
  - 1993–94 B13 `EB3[12]` reported as 2.6 L despite engine model GA16DE; `GB32` reported
    as 3.0 L despite SR20DE.
  - 2007 Sentra `AB61` reported as 3.5 L VQ35DE / 6 cyl.
  - `Sentra Classic` only has early-year patterns in vPIC, not the full Mexican run.
- Engine/fuel fields are sparse or missing for some schemas.
- Do not blindly copy raw pattern rows without validation; compare output to
  `spVinDecode`/vPIC API and keep only fields we can represent honestly.

## Recommended data tiers

Keep the library version separate from the data tier. Do not publish `0.2.0-lite`,
`0.2.0-compact` etc. Use one version (`0.2.x`) with optional data packs or artifacts.

| Tier | Contents | Approx. size | Default? |
|---|---|---|---:|---:|
| `lite` | WMI manufacturer, VIN validation, year/region/country, existing decoders | ~100–150 KB | yes |
| `compact` | Generated vPIC model + year + body + fuel (+ engine code if kept) | ~1–3 MB compressed / several MB raw | optional |
| `full` | Compact + displacement/cylinders/trim/series/plant/other vPIC fields | larger | optional |

Open question: should `compact` include engine model? Recommendation: omit engine model
initially (or make it opt-in) because vPIC engine data is the noisiest and adds ~1.4 MB raw
for popular brands. Keep model/year/body/fuel; displacement/cylinders/trim belong in `full`.

## Rule extraction and update script

Create `data/import_vpic_decoders.py` (name to be agreed) so updates are reproducible:

1. Accept a vPIC release (`YYYY_MM`) and either:
   - a local PostgreSQL dump path, or
   - download `vPICList_lite_YYYY_MM.custom.zip` from NHTSA downloads.
2. Optionally start a temporary `postgres:17-alpine` container, restore the dump with
   `pg_restore --no-owner --no-privileges`, and query schema `vpic`.
3. Load a config file listing:
   - brands to include,
   - fields/elements to export,
   - output tier(s) and format.
4. Query `wmi` / `wmi_make` / `make` / `wmi_vinschema` / `vinschema` / `pattern` /
   `element` / lookup tables. Resolve attribute IDs to values with
   `felementattributevalue()` or direct lookup tables.
5. Handle multi-make WMIs deterministically:
   - preserve existing known names where possible,
   - otherwise prefer vPIC `wmi.makeid` or a documented primary-make rule.
6. Filter/convert pattern keys (`*`, `[abc]`, year/WMI ranges) into a compact runtime
   format; group by `WMI + year range + schema`.
7. Write:
   - optional JSON/CSV source export,
   - compact runtime data pack(s) with metadata:
     `schema_version`, `vpic_version`, `source_url`, `fields`, `brands`, `counts`,
     `sha256`, `generated_at`,
   - optionally generated code tables for selected per-brand decoders.
8. Validate a sample of real/representative VINs against `spVinDecode` and fail on
   unexpected missing brands/fields.
9. Be idempotent and deterministic so a newer vPIC release produces a reviewable diff.

## Runtime design

### Generic data-driven option (recommended for 60 brands)
- Small core reader/decoder that loads a pack if installed.
- Resolve WMI + model year (with the existing 30-year cycle handling) to candidate
  schemas.
- Match VDS pattern rules (longest/most specific key; handle `*` and `[...]` classes);
  fill fields available in the pack.
- Fall back to WMI + year + existing manufacturer decoders/online API.
- Same behavior across Java/Python/TypeScript using the same generated pack schema.

### Per-brand generated code option (recommended for first targeted decoders)
Follow `docs/adding-decoders.md` for a first deliverable:
- Generate `NissanDecoder.java` / `NissanInfinitiDecoder.java` (or split per brand) with
  compact static maps for model/VDS/year/body/fuel.
- Generate `BMWDecoder.java` (17-character VIN patterns/check digit handled by
  `VINValidator`; vPIC rules still match VDS/year, not literal full-VIN lists).
- Generate `HondaAcuraDecoder.java` (may need splitting/chunking due to size).
- Hook selected decoders into `OfflineVINDecoder`; return only fields vPIC supports.
- Add Python/TypeScript equivalents only if parity is required for the release, or add
  generic pack support there first.

Decision needed from maintainer: generated per-brand Java classes vs generic data packs,
or both (per-brand code for a few popular makes, generic optional pack for the rest).

## Packaging and distribution

Keep the core library version `0.2.x`; data packs carry their own vPIC version.

- **Python**
  - core: `nhtsa-vin-decoder` (lite default)
  - optional: `nhtsa-vin-decoder[compact]` / `[full]` or separate
    `nhtsa-vin-decoder-data-compact` / `-data-full` distributions.
  - Avoid local version labels like `0.2.0+lite` on PyPI; separate packages/extras are cleaner.
- **Maven/Gradle**
  - `nhtsa-vin-decoder` core artifact + separate `-data-compact` / `-data-full` artifacts,
    or classifiers at the same version.
  - Gradle optional dependencies/feature variants; Maven consumers add the pack dependency.
- **npm/TypeScript**
  - core `@wal33d/nhtsa-vin-decoder` + optional `@wal33d/nhtsa-vin-decoder-data-compact`
    / `-data-full` packages.
- **Android**
  - Gradle product flavors/modules or downloaded optional packs; keep default lite small.

## Testing and validation plan

- Generator tests: deterministic output, expected counts, metadata/hash, brand/field filters.
- Python: offline lookup tests (WMI/year/existing + pack fields if installed).
- Java: JUnit tests for generated decoders and pack loader, including chunked class tests.
- TypeScript: Jest tests for WMI + pack lookup; update database-size expectations.
- Cross-check sample VINs per brand/decade against `spVinDecode`/NHTSA API; document known
  vPIC anomalies rather than testing them as ground truth.
- Test failure modes: missing pack, older pack schema, unknown WMI, invalid VIN, blank
  values, model-year boundary, multi-make WMI, 6-character WMI exclusion.
- CI: run Python/Java/TypeScript tests; optionally a nightly/manual validation job against
  a fresh vPIC release.

## Phases

### Phase 0 — Discussion with maintainer
- Decide data-driven packs vs generated Java decoders vs hybrid.
- Agree default lite behavior, optional pack packaging, field set, and acceptable sizes.
- Confirm whether generated data/code can be committed and how attribution/versioning works.

### Phase 1 — Generator prototype
- Build `data/import_vpic_decoders.py` with config, temporary Postgres restore, extraction,
  validation report, deterministic output.
- Export Nissan/Infiniti `model + body + fuel` rules; measure actual encoded/compressed size.

### Phase 2 — First decoder(s)
- Generate `NissanInfinitiDecoder.java` (or data pack + loader) and wire into
  `OfflineVINDecoder`.
- Tests with vPIC example VINs for Sentra B11–B19/Sentra Classic and a few Infiniti models.
- Decide whether to add Python/TS parity in the same PR or follow-up.

### Phase 3 — BMW + Honda/Acura
- Extend script/brand config; generate compact tables; handle BMW full-17 validation
  patterns and Honda/Acura size chunking.

### Phase 4 — Compact popular-brand pack
- Generate model/body/fuel (optionally engine) pack for the 60-brand list; compress/split
  as needed; keep lite default.

### Phase 5 — Full tier, docs, release
- Add displacement/cylinders/trim/series/plant if wanted; update docs, README, CHANGELOG,
  packaging, CI; tag release.

## Open questions for the maintainer

1. Do you prefer generated per-brand Java decoder classes (like `adding-decoders.md`) or a
   generic compact data pack, or both?
2. Is an optional data pack acceptable, and which package/distribution mechanism do you
   prefer for Python, Maven/Gradle and npm?
3. Should the default lite package stay WMI-only (plus existing manufacturer decoders), with
   model data optional?
4. Which fields should the first generated decoder expose besides model/year/body/fuel?
   Should engine/displacement be left out initially due to vPIC anomalies?
5. How should vPIC updates be versioned and attributed (release cadence, source URL, data
   version metadata)?
6. Is Python/TypeScript parity required for each decoder, or can Java lead first?
7. Any preference for binary/SQLite/gzip pack format or generated code size limits?
8. Should 6-character WMIs remain excluded (current PR #1) or be in a separate full pack?

## References

- NHTSA vPIC downloads: https://vpic.nhtsa.dot.gov/downloads/
- vPIC API: https://vpic.nhtsa.dot.gov/api/
- Decoder guide: `docs/adding-decoders.md`
- WMI database docs: `docs/WMI_DATABASE.md`
- Current WMI refresh PR: PR #1 (`update-vpic-2026-12`)
