`GeoCompare` stores data products in SQLite at `bin/default.sqlite`.

## Command structure

```bash
geocompare [--log-level LEVEL] [--version] <command> [subcommand] [options]
```

Top-level commands:

- `build`
- `query`
- `resolve`
- `export`

## Build

```bash
geocompare build /path/to/data
```

Notes:

- `build` auto-detects the latest ACS and gazetteer years present in the data directory.
- If overlay CSV files are present (`crime_data.csv`, `voter_data.csv`, `project_data.csv`), metrics are attached to profiles during build (`project_data.csv` is the canonical generic-custom file).
- If overlay manifest metadata is present (`overlays/overlay_manifest.json` or `overlays/manifest.json`), it controls overlay labels, sections, and ordering.
- Overlay metric names become queryable data identifiers (see [[Custom overlays]]).

## Query

### Search

```bash
geocompare query search "San Jose" -n 10
geocompare query search "san" --format json
```

### Profile

```bash
geocompare query profile "San Francisco city, California"
geocompare query profile "San Francisco city, California" --profile-view compact
```

### Similar (`GeoVector` distance)

```bash
geocompare query similar "Cupertino city, California" -s places+ny -n 15
geocompare query similar-app "Sunnyvale city, California" --universe counties --in-state nj
```

### Top / Bottom

```bash
geocompare query top per_capita_income -w population>=50000 -s places+
geocompare query bottom median_year_structure_built -s ny
```

### Nearest (physical distance)

```bash
geocompare query nearest "ZCTA5 94104" -s places+ -n 15
```

### Distance between two places

```bash
geocompare query distance "Los Angeles city, California" "San Francisco city, California"
geocompare query distance -k "Los Angeles city, California" "San Francisco city, California"
```

## Resolve

Use this when user input is ambiguous and you need canonical identifiers.

```bash
geocompare resolve "San Francisco, CA" --state ca -n 5
geocompare resolve "Springfield" --sumlevel 160 --format json
```

## Export

### Multiple rows

```bash
geocompare export rows "population :income :housing" -s places+ -w population>=100000
geocompare export rows "population :race" -s cbsas+
```

### Single profile

```bash
geocompare export profile "New York city, New York"
geocompare export profile "New York city, New York" --profile-view compact
```

## Output formats

Where supported:

- `--format table` (default)
- `--format json`
- `--format csv`
- `--wide` for wider non-truncated table output

## Common usage errors

- Invalid display label:
  - Run `geocompare query search "<name>"` and use the exact result.
- Empty result set:
  - Relax `--where` filters, broaden `--scope`, or increase `-n`.
- Confusing `nearest` vs `similar`:
  - `nearest` uses geographic distance; `similar` uses demographic vector distance.

## Help

```bash
geocompare --help
geocompare query --help
geocompare query similar --help
```

For argument syntax, see [[Argument types]].
