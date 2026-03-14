Use this page when adding custom metrics to GeoCompare profiles.

## Important: Manifest behavior

GeoCompare discovers overlay data files by filename under your data directory, and it also reads optional overlay manifest metadata from your overlay directory.

Supported manifest filenames:

- `overlays/overlay_manifest.json`
- `overlays/manifest.json`

Manifest metadata is optional, but when present it can control:

- metric labels
- profile section placement
- display ordering
- display formatting hints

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

`fetch_overlays.py` merges into existing canonical overlay files when they already exist. This is especially useful for incremental voter imports, such as adding one state at a time without overwriting earlier states.

## Required columns and value rules

- A `GEOID` column is required (case-insensitive match for header only).
- Metric columns must be numeric (values are parsed as floats).
- Blank or non-numeric metric values are skipped.
- GEOID matching accepts full/short forms (for example `1600000US0667000` and `0667000` can match the same profile).
- Overlay matching is geo-level aware when a geo-level metric is present, which prevents collisions such as county `01003` matching ZCTA `01003`.

## Geo-level-aware matching

If your custom overlay may contain duplicate short GEOIDs across geography types, include a geo-level metric so GeoCompare can match only the intended summary level.

Common example:

- `social_geo_level_code=50` for counties
- `social_geo_level_code=860` for ZCTAs

Without a geo-level code, legacy behavior can still match the same short GEOID across multiple levels.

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

Voter overlays may also be partial. `registered_voters` can be imported on its own without party breakout columns.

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
  "overlay": "custom-overlay",
  "metrics": [
    {
      "key": "project_custom_index",
      "label": "Custom index",
      "section": "PROJECT DATA",
      "type": "score",
      "order": 10
    },
    {
      "key": "project_access_score",
      "label": "Access score",
      "section": "PROJECT DATA",
      "type": "score",
      "order": 20
    }
  ]
}
```

Manifest field notes:

- `key`: canonical data identifier
- `label`: display label in profiles and exports
- `section`: profile section such as `PROJECT DATA`
- `type`: formatting hint such as `score`, `count`, `integer`, `rate`, `pct`
- `order`: sort order within the section
