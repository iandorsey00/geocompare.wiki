If setup fails at any step, open an issue with the command you ran and the full error text.

## Supported platforms

- macOS is the primary supported platform.
- Linux and WSL are expected to work with minimal changes.
- Windows may work, but current development/testing is primarily Unix-like shells.

## Prerequisites

- Python 3.9+
- `unzip`
- Enough free disk space for ACS + gazetteer data (multi-GB)

## Install GeoCompare

```bash
git clone https://github.com/iandorsey00/geocompare.git
cd geocompare
python3 -m pip install -e .
```

## Prepare source data

GeoCompare does not bundle Census files. The recommended workflow is to fetch the latest compatible ACS + gazetteer files automatically:

```bash
python3 scripts/fetch_latest_acs.py --out-dir /path/to/data
```

Optional refresh modes:

```bash
# Archive currently managed files before refetching
python3 scripts/fetch_latest_acs.py --out-dir /path/to/data --archive-existing

# Delete currently managed ACS/gazetteer files before refetching
python3 scripts/fetch_latest_acs.py --out-dir /path/to/data --clean
```

Manual download still works if you prefer managing files yourself. Put ACS files, geography files, the table lookup file, and gazetteer extracts in one directory.

## Build year detection

`geocompare build` auto-detects:

- latest ACS year from `g<YEAR>5*.csv` or `g<YEAR>5*.txt`
- latest gazetteer year from `<YEAR>_Gaz_place_national.txt`

The state gazetteer file is resolved with backward compatibility (`<YEAR>_Gaz_state_national.txt`, then fallback candidates).

## Optional overlays

You can enrich profiles with local overlays by placing files in your data directory:

- `overlays/crime_data.csv`
- `overlays/voter_data.csv`
- `overlays/project_data.csv` (canonical filename for general custom metrics)

Overlay files should include a `GEOID` column plus numeric metric columns.

Optional overlay manifest metadata is also supported via `overlays/overlay_manifest.json` or `overlays/manifest.json`.

`python3 scripts/fetch_overlays.py` merges into existing canonical overlay files, so voter overlays can be imported incrementally instead of overwriting earlier rows.

For exact data identifier names, derivations, and manifest guidance, see [[Custom overlays]].

## Build data products

```bash
geocompare build /path/to/data/dir
```

On success, GeoCompare writes `bin/default.sqlite`.

## Verify installation

```bash
geocompare query search "San Francisco" -n 5
geocompare query profile "San Francisco city, California"
```

## Troubleshooting

- `command not found: geocompare`:
  - Re-run `python3 -m pip install -e .` from the repo root.
- Build fails with missing files:
  - Confirm ACS files, lookup file, and gazetteer extracts are present in the build directory.
- Fetch script exits early with rate-limit messaging:
  - Retry later or reduce retries with `--max-attempts`.
- `Sorry, there is no geography with that name.`:
  - Use `geocompare query search "<name>"` first, then copy the exact display label.
- Slow first run:
  - Normal during `build`; query performance is much faster after products are created.

## Data versions

GeoCompare is no longer pinned to one static ACS/gazetteer year in docs. Build uses the newest compatible files found in your input directory.
