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
git clone https://github.com/iandorsey00/geodata.git
cd geodata
python3 -m pip install -e .
```

## Prepare source data

GeoCompare does not bundle Census files. Download and place required files in one data directory.

1. Download ACS 2020 5-year data (all geographies except tracts/block groups):
   - [All_Geographies_Not_Tracts_Block_Groups.zip](https://www2.census.gov/programs-surveys/acs/summary_file/2020/data/5_year_entire_sf/All_Geographies_Not_Tracts_Block_Groups.zip)
2. Extract nested zip files and flatten into your data directory.
3. Download table lookup metadata:
   - [ACS_5yr_Seq_Table_Number_Lookup.txt](https://www2.census.gov/programs-surveys/acs/summary_file/2020/documentation/user_tools/ACS_5yr_Seq_Table_Number_Lookup.txt)
4. Download and extract 2023 gazetteer files into the same data directory:
   - [ZCTA](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2023_Gazetteer/2023_Gaz_zcta_national.zip)
   - [Places](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2023_Gazetteer/2023_Gaz_place_national.zip)
   - [Counties](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2023_Gazetteer/2023_Gaz_counties_national.zip)
   - [CBSA](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2023_Gazetteer/2023_Gaz_cbsa_national.zip)
   - [Urban Areas](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2023_Gazetteer/2023_Gaz_ua_national.zip)
5. Keep the custom state gazetteer shipped in this repo available:
   - `data/2019_Gaz_state_national.txt`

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
  - Confirm ACS files, lookup file, and gazetteer extracts are all in one directory.
- `Sorry, there is no geography with that name.`:
  - Use `geocompare query search "<name>"` first, then copy the exact display label.
- Slow first run:
  - Normal during `build`; query performance is much faster after products are created.

## Tested data combination

Most recently tested with ACS 2020 5-year summary files and 2023 gazetteer files (as of March 7, 2026).
