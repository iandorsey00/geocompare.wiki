Use this page when adding custom metrics to GeoCompare profiles.

## Important: Manifest behavior

GeoCompare does **not** read a manifest file directly. It discovers overlays by filename under your data directory.

If you maintain your own manifest for ETL or repeatability, use it as a pipeline input and write canonical CSVs that GeoCompare expects.

## Canonical overlay file locations

Put overlay files under:

```text
<data_dir>/overlays/
```

Supported filenames:

- `crime_data.csv`
- `voter_data.csv`
- `project_data.csv`

Note: `project_data.csv` is just the current canonical filename for general custom metrics. It is not tied to any specific project.

You can also generate canonical crime/voter overlays from raw sources:

```bash
python3 scripts/fetch_overlays.py \
  --out-dir /path/to/data \
  --crime-source /path/or/url/to/crime.csv \
  --voter-source /path/or/url/to/voter.csv
```

## Required columns and value rules

- A `GEOID` column is required (case-insensitive match for header only).
- Metric columns must be numeric (values are parsed as floats).
- Blank or non-numeric metric values are skipped.
- GEOID matching accepts full/short forms (for example `1600000US0667000` and `0667000` can match the same profile).

## Data identifier naming (for queries/exports)

All overlay metrics become data identifiers usable in commands such as:

```bash
geocompare query top <data_identifier>
geocompare export rows "<data_identifier>"
geocompare query top population --where <data_identifier>>=<value>
```

### Crime overlay identifiers

Expected input keys in `crime_data.csv`:

- `violent_crime_count`
- `property_crime_count`
- `total_crime_count`

Auto-derived identifiers (if not provided and population exists):

- `violent_crime_rate`
- `property_crime_rate`
- `total_crime_rate`

### Voter overlay identifiers

Expected input keys in `voter_data.csv`:

- `registered_voters`
- `democratic_voters`
- `republican_voters`
- `other_voters`

Auto-derived identifiers (if not provided and registered voters exists):

- `democratic_voters_pct`
- `republican_voters_pct`
- `other_voters_pct`

### General custom overlay identifiers

Input keys from `project_data.csv` are normalized and exposed as `project_*` data identifiers.
Treat `project_*` as generic custom metric identifiers.

Example:

- Input column: `custom_index`
- Data identifier: `project_custom_index`

## Canonical CSV examples

`overlays/project_data.csv`

```csv
GEOID,custom_index,access_score
1600000US0667000,0.382,73.5
06075,0.415,81.2
```

`overlays/crime_data.csv`

```csv
GEOID,violent_crime_count,property_crime_count,total_crime_count
1600000US0667000,2800,13400,16200
```

`overlays/voter_data.csv`

```csv
GEOID,registered_voters,democratic_voters,republican_voters,other_voters
1600000US0667000,420000,255000,132000,33000
```

## Build and verify

Rebuild after adding/updating overlays:

```bash
geocompare build /path/to/data
```

Verify identifiers:

```bash
geocompare query top project_custom_index -s places+ca -n 10
geocompare query top violent_crime_rate -s places+ca -n 10
geocompare query top democratic_voters_pct -s places+ca -n 10
geocompare export rows "project_custom_index violent_crime_rate democratic_voters_pct" -s places+ca -n 25
```

## Optional manifest template (for your own pipeline)

This is a suggested structure for your own workflow automation:

```json
{
  "version": 1,
  "data_dir": "/path/to/data",
  "overlays": [
    {
      "name": "custom_metrics",
      "source": "/path/to/custom_metrics.csv",
      "destination": "overlays/project_data.csv",
      "geoid_column": "GEOID",
      "metrics": [
        { "source_column": "custom_index", "identifier": "project_custom_index", "type": "float" },
        { "source_column": "access_score", "identifier": "project_access_score", "type": "float" }
      ]
    }
  ]
}
```
