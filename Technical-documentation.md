## Program structure

*As of 2021-03-20, this documentation is slightly out of date, but still mostly accurate. With the introduction of a GUI, all command-line interface-specific code was moved to `cli.py`. Also, `__main__.py` was renamed `engine.py`, and that file is now used by `gui.py` and `cli.py` to obtain data for their specific purposes.*

```
geodata
|-- engine.py
|-- cli.py
|-- gui.py
|-- database
    |-- Database.py
|-- datainterface
    |-- DemographicProfile.py
    |-- GeoVector.py
|-- tools
    |-- data
    |-- CountyTools.py
    |-- geodata_safedivision.py
    |-- geodata_typecast.py
    |-- initialize_sqlalchemy.py
    |-- KeyTools.py
    |-- StateTools.py
    |-- SummaryLevelTools.py
```

### engine.py

This file contains high-level functions to process data. **Note that in cli.py (which contains code for geodata's command-line interface), `args` are passed directly to engine.py methods with `**vars(args)`. Because `args` contains a `func` keyword argument, most methods within engine.py specify a `**kwargs` parameter to absorb any extra keyword arguments. See [cli.py](#clipy) for more information.**

Data is contained in either `DemographicProfile` instances (see [DemographicProfile.py](#demographicprofilepy)) or `GeoVector` instances (see [GeoVector.py](#geovectorpy)).

For there to be data displayed, the data products must first be created from the data files. In this file, the method that does this called `create_data_products(path)`. The database creation process is explained in [Data product creation](#data-product-creation).

`load_data_products()` loads the [pickle](https://docs.python.org/3/library/pickle.html) for the data products.

`initialize_database()` returns the data product dictionary.

#### Other helper methods for data display

##### `context_filter`

This function does context filtering for `DemographicProfile` or `GeoVector` instances. In other words, it plays a large role in filtering data to display.

Specification:

```
context_filter(input_instances, context, geofilter, gv=False)
```

For `DemographicProfiles`, it's most commonly used like this:

```
dpi_instances = Engine.d['demographicprofiles']
dpi_instances = context_filter(dpi_instances, context, geofilter)
```

This gets us a list of `DemographicProfiles` filtered by context.

#### Methods for obtaining data

| Data product | Method |
|-----------|---------|
| GeoVectors | `compare_geovectors` |
| `DemographicProfiles` | `get_dp` |
| Highest and lowest values (extreme values) | `extreme_values` |

#### Typical algorithm for data display

geodata makes it easy to manipulate data instances for useful output. The general algorithm is as follows:

* Load the data
* Filter the data
* Display the data

##### Loading data

Most data display methods will use:

```
data_instances = Engine.d[DATA_INTERFACE_TYPE]
```

For example:

```
dpi_instances = Engine.d['demographicprofiles']
```

##### Filtering data

The `context_filter` function is useful for filtering by context and group.

```
dpi_instances = context_filter(dpi_instances, context, geofilter)
```

Other than that, the Python built-in functions [`filter`](https://docs.python.org/3/library/functions.html#filter) and [`sorted`](https://docs.python.org/3/library/functions.html#sorted) can be used for determine what data is to be displayed.

### Database.py

See [Data product creation](#Data-product-creation)

## Data product creation

The file that creates the data products is `database/Database.py`.

In this file, a `cursor` object from the [`sqlite3`](https://docs.python.org/3.8/library/sqlite3.html) library is used for database operations.

### Types of data files

* Gazetteer files – Files that start with `2019_Gaz`. They contain geographic information about geographies, like latitude and longitude coordinates. Currently, geodata only uses the `ALAND_SQMI` field to calculate population densities.
* ACS_5yr_Seq_Table_Number_Lookup.csv – This contains information about data fields, such the column descriptions, sequence numbers (what files the data is located in) and positions (between which pairs of commas the data is located).
* Data files – Series of data files organized by state plus US data files for geographies not fully contained within states. Format: `e2018STSEQ000.txt`, where `ST` is the two-letter abbreviation for that state (or `US`) and SEQ is the three-digit sequence number. For example, `e20185al001000.txt`. A row of data in these files is uniquely identified by the `STATE` and `LOGRECNO` fields.
* Geography files – Format: `20185st.csv`, where st is the two-letter state abbreviation (or `us`). These files provide metadata for geographies, such as `GEOID`s and `LOGRECNO`s, summary levels (see [[About the U.S. Census Bureau#Geographies]], and display labels (geography names). These files can be joined to data files using state abbreviations and `LOGRECNO`s.

*Note: Files that start with `m` are margin of error files. geodata doesn't currently provide margin of error information, and these files are currently not used in geodata.*
* 

### Creation algorithm

* Create `table_metadata` table – The names of the columns and where to find them
* Create `geographies` table – Geography names and how to join them to `geoheaders`
* Create `geoheaders` table – Geographic information about geographies
* Get the information we need to get the data
  * Specify table IDs and line numbers (which are known as data identifiers of the format `TABLEID_LINENUMBER` once put together, for example `B01003_1`)
  * Get table metadata
  * Get sequence numbers (so that we know what files to read from)
  * From the sequence numbers, get the needed files
  * Get the needed positions (find out which two commas to read between)
* Create the `data` table using the information above – Demographic information about geographies
  * Data inserted using `WHERE` statements by state and `LOGRECNO` columns
* Join the `geographies`, `geoheaders` and `data` tables together into a table called `geodata`
* Create `DemographicProfile` instances using the `geodata` table
* Calculate medians and standard deviation for data for use with `GeoVectors`
* Create `GeoVector` instances using the `geodata` table plus median and standard deviation data

### General algorithm for table creation

* Set a table name, e.g. `this_table_name = 'table_metadata'`.
* Get columns using the helper method `get_tm_columns`, for example `columns = self.get_tm_columns(self.path)`. This is a list of column names.
* Get the column definitions, for example `column_defs = list(map(lambda x: x + ' TEXT', columns))`. This is a list of strings with the column definitions in SQL format to be used by SQLite.
* Get the path of the file from which to read rows.
* Read the rows with [`csv.reader`](https://docs.python.org/3/library/csv.html).
* Actually create the table with `create_table`.
* Print some lines of the table for debugging purposes, often with `debug_output_table`.

## Other files

### `DemographicProfile.py`

Import statement:

```
from datainterface.DemographicProfile import DemographicProfile
```

geodata's primary class for storing demographic data.

The class requires a `db_row` argument, which is provided in `Database.py` by having `sqlite3.cursor` execute `SELECT * FROM geodata` after creation of the `geodata` table (see `Database.py`). If the instance represents a place (summary level `150`), the class also uses `CountyTools.py` (see below) to determine what county/ies the contain the place. The names of the county/ies are stored in the `self.counties_display` list.

`self.rh` (row headers) is a dictionary that stores row headers primarily for CLI display. It is equivalent to `self.inc * '_' + self.rl`. See below.
* `self.rl` (row labels) is a dictionary that stores only the labels of each comp in human-readable format. For example: "Median household income" instead of `median_household_income`.
* `self.ind` (indentation) is an integer specifying by how many spaces `self.rl` should be indented for CLI purposes.

`self.rc` (raw components) store raw data for components (see [[Argument types#Comps|Argument-types#comps--components-compounds-and-their-categories]] that comes straight from the database. It can be useful for sorting and filtering.

`self.fc` (formatted components) store components meant for printing.

`self.c` (compounds) store compounds – the result of arithmetic operations on components (for example, the percent of people 25 and older with a bachelor's degree).

`self.fcd` (formatted compounds) store compounds meant for printing.

To the extent possible, the keys of the dictionary above are kept consistent. For more information about the keys, see [[Argument types#Comps|Argument-types#comps--components-compounds-and-their-categories]].

 Most of the remainder of the file is used for displaying representations of class instances.

### `GeoVector.py`

Import statement:

```
from datainterface.DemographicProfile import DemographicProfile
```

As in `DemographicProfile` above, this class requires a `db_row` argument, which is provided in `Database.py` by having `sqlite3.cursor` execute `SELECT * FROM geodata` after creation of the `geodata` table (see `Database.py`). Other than that, it also requires dictionaries containing the medians and standard deviations for the data in each `db_row`. These dictionaries are created in `Database.py` with the help of [numpy](https://numpy.org/) (see lines 581-636 in `Database.py`).

Also as in `DemographicProfile` above, `GeoVector` instances create `self.counties_display`, a list storing the county/ies that contain the places (summary level `150`).

Note that the word "component" has multiple meanings in geodata. In the way it is used in `DemographicProfiles` above, it means data pulled straight from the Census data files. In `GeoVectors`, however, it refers to a component of the vector; that is, the value for each dimension (see [[Glossary]]).

`self.d` (data) stores the raw data from `db_row`.

`self.rs` (raw subcomponents) stores the raw numerical values for each subcomponent.

`self.med` (medians) store medians for each subcomponent.

`self.sd` (standard deviations) store standard deviations for each subcomponent.

After these dictionaries are finished, the subcomponent scores are calculated, and their results are stored in `self.s`. For information regarding the calculation method for subcomponent scores, see [[Commands#the-geovector-score-calculation-method-in-detail]].

Key names are kept consistent to the extent possible between dictionaries listed above.

Finally, the subcomponent scores are weighted, then stores in `self.ws`. Most of the remainder of the file is used for displaying representation of class instances.

### data

Import statement:

```
from tools.data.[...] import [...]
```

Import example:

```
from tools.data.county_geoid_to_name import county_geoid_to_name
```

*Note: All GEOIDs below refer to short GEOIDs; that is the part of the long GEOIDs that occur after `US`.*

* `county_geoid_to_name.py` contains a dictionary meant to convert county GEOIDs to names (display labels).
* `county_name_to_geoid.py` contains a dictionary meant to convert county names (display labels) to GEOIDs.
* `county_names.py` contains a list of county names.
* `county_to_places.py` contains a dictionary meant to convert county GEOIDs to place GEOIDs that are fully or partially contained inside the county.
* `places_to_county.py` contains a dictionary meant to convert place GEOIDs that are fully or partially contained inside the county to county GEOIDs.

### `geodata_safedivision.py`

Import statement:

```
from tools.geodata_safedivision import gdsd
```

Many compounds in geodata are produced by dividing the number of people by the total population of a geography. Unfortunately, many geographies have a population of zero, which results in division by zero. This file provides a method `gdsd` for more control over what happens when division by zero is encountered. As a result, geodata always uses `gdsd` when creating compounds.

#### `gdsd`

Specification:

```
gdsd(dividend, divisor, verbose=False, divbyzero=0)
```

Returns the quotient of `dividend` and `divisor`, unless the divisor is 0, in which case `divbyzero` is returned. If `verbose` is set to `true`, more information about the actions of `gdsd` is printed to `stdout`.

### `geodata_typecast.py`

Import statement:

```
from tools.data.geodata_typecast import gdt, gdti, gdtf
```

`gdt` stands for "geodata typecast." It and its wrapper functions `gdti` and `gdtf` are meant to clean up dirty data and tolerate errors.

Specifications:

```
gdt(input_val, dtype='default', verbose=False, not_num=numpy.nan, allow_negs=True)
```

* `input_val` – The value to be converted.
* `dtype` – If set to `'default'`, `gdt` decides what number format to convert the `input_val` to. If it's `'int`, geodata will convert to an `int` (any fractional value with be truncated). If it's `'float'`, `gdt` will output the `input_val` as a float.
* `not_num` – What number to return if there are no digits whatsoever in the `input_val`.
* `allow_negs` – If false, the character `-` is treated as garbage and ignored. If true, the first occurance of `-` is treated as a negative sign.

### `initialize_sqlalchemy.py`

[SQLAlchemy](https://www.sqlalchemy.org/) was used in earlier version of geodata to help manage object relations. However, due to bad performance (the data products used to take about a half an hour to create on my machine), only the `sqlite3` library for Python is still used to create the databases. As a result, this file is not currently used in geodata.

### `KeyTools.py`

Import statement:

```
from tools.KeyTools import KeyTools
```

The original vision for `KeyTools` was to be able to easily join data from many files in which place names aren't necessarily consistent and where there are no standard geography IDs. Currently, this is considered beyond the scope of geodata.

Keys, however, are still used to specify groups in contexts (see [[Argument-types#contexts]]). `self.key_to_county_name` and 'self.county_name_to_key` are both used to county name/key conversion. The key parts are used for groups within contexts.

### `StateTools.py`

Provides facilities to convert to and from abbreviations, short state GEOIDs, and state names.

* `self.name_to_geoid`
* `self.get_state(geoname)` – For input of the format "GEONAME, STATE", get the "STATE" portion. For example, if `geoname` were "Albany city, New York", the function would return "New York".
* `self.get_abbrevs(lowercase=False, inc_us=False)` – If `inc_us` is true, "United States" would return "US" or "us" depending on the value of `lowercase`.
* `self.get_abbrev(name, lowercase=False)` – Transforms a state name into its abbreviation.
* `self.get_name(abbrev)` – Transforms a state abbreviation into its name.

### `SummaryLevelTools.py`

Import statement:

```
from tools.SummaryLevelTools import SummaryLevelTools
```

geodata currently supports the following summary levels. For more information about summary levels, see [[About-the-U.S.-Census-Bureau#geographies]].

| Summary level code | Description |
|---------------|-------------|
| `040` | State |
| `050` | County |
| `160` | Place |
| `310` | CBSA (core-based statistical area). These consist of metro (metropolitan) areas and micro (micropolitan) areas. |
| `400` | Urban area |
| `860` | ZCTA (zip code tabulation area, five digits) |

* `unpack_context(context)` – This is used to process strings provided for the optional context (`-c`) argument. See [[Argument types#contexts]]. It returns the following tuple:

```
(universe_sl, group_sl, group)
```

where `universe_sl` is the summary level code of the universe, `group_sl` is the summary level code of the group, and group is the group part of the context string.

## Other algorithms

### How to process contexts

Execute the following:

```
from tools.SummaryLevelTools import SummaryLevelTools
slt = SummaryLevelTools()
universe_sl, group_sl, group = slt.unpack_context(args.context)
```

(`args.context` comes from command-line processing at the bottom of `__main__.py`.) See above for an explanation of `slt.unpack_context`. Conditionals can then be written to filter instances of `DemographicProfile` in order to display the needed data. See [[Argument types#contexts]] and [DemographicProfile.py](#demographicprofilepy).

### Adding more data (line numbers) to geodata

Of course, data products will need to be recreated once more data is added to geodata. See [[setup]].

In `Database.py`, add the table ID and line number to `self.line_numbers_dict`, near line 304. Search through [ACS_5yr_Seq_Table_Number_Lookup.csv](https://www2.census.gov/programs-surveys/acs/summary_file/2018/documentation/user_tools/ACS_5yr_Seq_Table_Number_Lookup.csv) for the needed sequence and line number.

Look near line 581 in `Database.py`. Add the data identifier (format: SEQNUM_LINENUM, for example `B01003_1` to the `rows.append` statement. See [Database.py](#databasepy).

Determine what key you would like to use for the data, then add it to the data dictionaries in `DemographicProfile.py`. If you'd like the data to appear in a `DemographicProfile`, add the relevant print statement to the bottom of that file. If you'd like that new comp to be involved in `GeoVector`, add the data in that file as well. See [DemographicProfile.py](#demographicprofilepy) and [GeoVector.py](#geovectorpy).

## Displaying the data

cli.py and gui.py import the class Engine from [engine.py](#enginepy), then display data for the command-line interface (CLI) and the graphical user interface (GUI), respectively.

### cli.py

Arguments are parsed using the [argparse](https://docs.python.org/3/library/argparse.html) library. There is a [bug](https://stackoverflow.com/questions/48648036/python-argparse-args-has-no-attribute-func) in argparse when too few arguments are passed; therefore the `args.func(args)` line is within a `try`/`except` clause.

Methods in cli.py are similar to those in engine.py, and Engine is imported in `__init__`. The general algorithm for data display for a command is:

* Use engine.py to obtain filtered data. `args` are passed directly to engine.py methods with `**vars(args)`. Because `args` contains a `func` keyword argument, most methods within engine.py specify a `**kwargs` parameter to absorb any extra keyword arguments. For example, extreme values are obtained with

  ```
  evs = self.engine.extreme_values(**vars(args), lowest=lowest)
  ```

* Print the data, often using helper methods to DRY out code.

### gui.py

The GUI library used is [tkinter](https://docs.python.org/3/library/tkinter.html). Like in cli.py, Engine is imported in `__init__`. Data is obtained from comboboxes using the get() method, then decoded using a fetched [DemographicProfile](Commands#demographicprofiles) to match the label for each [comp](Argument-types#comps--components-compounds-and-their-categories). Methods exist for viewing DemographicProfile, [extreme values](Commands#highest-and-lowest-values), and [GeoVectors](Commands#geovectors). Where appropriate, buttons within the GUI also allow the user to more conveniently these three types of data, each of which are displayed in their own windows.