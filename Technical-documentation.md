## Scope

This page documents the **current architecture** at a high level.

For code-level details, see:

- `geocompare/interfaces`
- `geocompare/services`
- `geocompare/engine.py`
- `geocompare/repository`
- `geocompare/database`
- `doc/architecture.md`

## Runtime layers

- Interfaces: CLI (`geocompare`) and GUI (`geocompare-gui`)
- Service layer: `QueryService` facade
- Engine layer: orchestration and domain workflows
- Repository layer: SQLite-backed persistence and query acceleration
- Database/build layer: ingest pipeline from Census source files

## Persistence model

- SQLite is the only runtime backend.
- Data file: `bin/default.sqlite`
- Repository stores:
  - full data products payload
  - query-optimized demographic profile/geovector tables

## Schema versioning and migrations

- Schema version is tracked in `schema_version`.
- `CURRENT_SCHEMA_VERSION` in `SQLiteRepository` is the source of truth.
- On startup:
  1. Ensure schema-version table exists.
  2. Initialize missing row.
  3. Apply stepwise migrations if needed.
  4. Fail fast if DB schema is newer than supported code.

## CLI and command dispatch

- Entry point: `geocompare.interfaces.cli:main`
- Program name: `geocompare`
- CLI uses argparse subcommands and routes to `QueryService` methods.

## Build pipeline (high-level)

`geocompare build <data_dir>`:

1. Reads ACS/geography/gazetteer source files.
2. Constructs normalized internal data products.
3. Writes/updates SQLite data products.
4. Makes query/export commands available.

Current build behavior:

- Auto-detects latest ACS year from `g<YEAR>5*.csv` or `g<YEAR>5*.txt`.
- Auto-detects latest gazetteer year from `<YEAR>_Gaz_place_national.txt`.
- Loads optional overlay manifest metadata from `overlays/overlay_manifest.json` or `overlays/manifest.json` when present.
- Applies optional local overlays (`crime_data.csv`, `voter_data.csv`, `project_data.csv`) when present; `project_data.csv` is the canonical generic-custom overlay file.
- Uses geo-level-aware overlay matching when overlay metadata includes geography-level hints, which prevents cross-level GEOID collisions.

## Query model (high-level)

`query` commands typically do:

1. Resolve inputs (`display_label`, `context`, `filter`).
2. Load candidate rows from repository.
3. Apply context and filter constraints.
4. Compute ranking/distance where needed.
5. Return table/json/csv output.

## Notes on historical docs

Older docs described pickle-based storage and legacy module layout from earlier versions. Current behavior is SQLite-based and follows the layered architecture above.
