`GeoCompare` stores data products in SQLite at `bin/default.sqlite`.

## Command structure

```bash
geocompare [--log-level LEVEL] [--version] <command> [subcommand] [options]
```

Top-level commands:

- `build` (aliases: `createdb`, `ingest`, `c`)
- `query` (aliases: `view`, `show`, `q`, `v`)
- `resolve` (aliases: `key`, `id`)
- `export` (aliases: `tocsv`, `csv`, `e`, `t`)
- `search` (legacy top-level alias for `query search`)

## Build

```bash
geocompare build /path/to/data
```

Notes:

- `build` auto-detects the latest ACS and gazetteer years present in the data directory.
- If overlay CSV files are present (`crime_data.csv`, `project_data.csv`, `social_alignment.csv`), metrics are attached to profiles during build.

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
geocompare query similar "Cupertino city, California" -c ny:nassau -n 15
geocompare query similar-app "Sunnyvale city, California" -c counties+nj
```

### Top / Bottom

```bash
geocompare query top per_capita_income -f population:gteq:50000 -c p+
geocompare query bottom median_year_structure_built -c ny
```

### Nearest (physical distance)

```bash
geocompare query nearest "ZCTA5 94104" -c p+ -n 15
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
geocompare export rows "population :income :housing" -c places+ -f population:gteq:100000
geocompare export rows "population :race" -c cb+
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
  - Relax `-f` filters, broaden `-c` context, or increase `-n`.
- Confusing `nearest` vs `similar`:
  - `nearest` uses geographic distance; `similar` uses demographic vector distance.

## Help

```bash
geocompare --help
geocompare query --help
geocompare query similar --help
```

For argument syntax, see [[Argument types]].
