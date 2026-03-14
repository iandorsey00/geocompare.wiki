Welcome to the GeoCompare wiki.

![GeoCompare screenshot](https://raw.githubusercontent.com/iandorsey00/geocompare/master/doc/img/geodata-screenshot.png "GeoCompare screenshot")

## What is GeoCompare?

GeoCompare is a local-first tool for exploring U.S. demographic and geographic data.

## Documentation assumptions

This wiki is aligned with the current `main` branch (`geocompare` version `0.6.11`) as of **March 14, 2026**.

## Quick start

```bash
python3 -m pip install -e .
python3 scripts/fetch_latest_acs.py --out-dir /path/to/data
geocompare build /path/to/data
geocompare query search "san francisco"
geocompare query profile "San Francisco city, California"
```

## Sections

* [[Goals]]
* [[Setup]]
* [[Custom overlays]]
* [[Tutorial]]
* [[Argument types]]
* [[Commands]]
* [[GUI]]
* [[Technical documentation]]
* [[Glossary]]
* [[About the U.S. Census Bureau]]
* [[Future development]]
