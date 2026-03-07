Note: Words in _italics_ appear as entries elsewhere in the glossary.

**Category** – A group of _comps_ that can be used as shorthand to specify multiple _comps_ for the `geocompare export rows` command. See [[Commands]].

**Comp** – Refers to _component_ (sense 1) and _compound_. See [[Argument-types#comps--components-compounds-and-their-categories]].

**Component**
1. One of the two types of _comps_, the other being _compound_. Data extracted directly from vanilla files provided by the U.S. Census Bureau.

2. (`GeoVectors`) One of the values used to calculate a coordinate for the position of a `GeoVector`. It is either comprised of a single _subcomponent_ or a combination of similar _subcomponents_.

**Compound** – Data not available directly from vanilla Census files. Most often, it is a ratio of a certain population subclass and the total population.

**Context** – An argument type used to specify what geographies to display. It consists of a _universe_ (sense 1) and a _group_. See [[Argument types#contexts]].

**Data files** – Data files that provide demographic data about geographies. File name format: `e20185[st][seq_num]000.txt`. Example: `e20185ak0001000.txt`.

**Data interface** – Classes that allow GeoCompare to interact with Census data, located in the `geocompare/datainterface` package. The two current data interfaces are _`DemographicProfile`_ and _`GeoVector`_.

**`DemographicProfile`** – The primary class used in GeoCompare for representing geographies and storing demographic information. See [Technical documentation#DemographicProfile.py](Technical-documentation#demographicprofilepy)

**Display label** – The name of the geography and the label the U.S. Census Bureau to describe a particular _GEOID_. For example, "Seattle city, Washington".

**Gazetteer files** – Files that provide geographic information about geographies. Current build logic detects the latest available `<YEAR>_Gaz_*_national.txt` files in your data directory.

**Geographic identifier** – An identifier inside _geography files_ that uniquely identify a geography. See the U.S. Census Bureau's [article](https://www.census.gov/programs-surveys/geography/guidance/geo-identifiers.html) on the matter.

* **Short geographic identifier** – The part of the geographic identifier after the country code `US`. Unfortunately, they do _not_ uniquely identify geographies.

* **Long geographic identifier** – The entire geographic identifier.

**Geography files** – Files that provide Census metadata about geographies, include the geo ID and `LOGRECNO`. File name format: `g<YEAR>5[st].csv` (for example, `g20245al.csv`). GeoCompare also supports `.txt` geography files.

**GEOID**, **geo ID** – See _geographic identifier_.

**`GeoVector`** – A _data interface_ that converts demographic data into scores of 1 to 100 that are used as _components_ (sense 2) to position multi-dimensional vectors representing each place. Distances between two `GeoVectors` can be calculated to find the degree of demographic similarity between two geographies.

**Group** – A part of a _context_ that represents a geography that constrains the geographies to be displayed. See [[Argument types#contexts]].

**Long GEOID**, **Long geo ID** – See _geographic identifier_.

**Line number** – The row a certain _Table ID_ that contains the data specified. See _data file_.

**`LOGRECNO`** – The column on which other U.S. Census Bureau _data files_ and _geography files_ can be joined. They are only unique within a state context, so any joins will have to include the state as well.

**Sequence number** – A reference to which _data files_ have a particular _line number_ exists.

**Short GEOID**, **Short geo ID** – See _geographic identifiers_.

**Summary level** – A type of geography. Examples include place, state, and county.

* **Summary level code** – A three digit code representing a summary level.

Currently, GeoCompare supports the following summary level codes.

| Summary level code | Description |
|---------------|-------------|
| `040` | State |
| `050` | County |
| `160` | Place |
| `310` | CBSA (core-based statistical area). These consist of metro (metropolitan) areas and micro (micropolitan) areas. |
| `400` | Urban area |
| `860` | ZCTA (zip code tabulation area, five digits) |

**Universe**
1. A part of a _context_ that specifies the type of geographies to display. See [[Argument types#contexts]].

2. For a particular table, the demographic class that all line number belong to. For example, the universe of many tables is the total population.
