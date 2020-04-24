## Program structure

```
geodata
|-- __main__.py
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

### `__main.py__`

This file parses arguments (using the official Python library [`argparse`](https://docs.python.org/3/library/argparse.html)) and contains high-level functions to display data.

Data is contained in either `DemographicProfile` instances (see [[Technical documentation#DemographicProfile.py|#DemographicProfile.py]] or `GeoVector` instances (see [[Technical documentation#GeoVector.py|#GeoVector.py]]).

For there to be data display, the data products must first be created from the data files. In this file, the method that does this called `create_data_products(args)`. The database creation process is explained in [#Database creation].

`load_data_products()` loads the [pickle](https://docs.python.org/3/library/pickle.html) for the data products.

`initialize_database()` returns the data product dictionary.

#### Other helper methods for data display

##### `context_filter`

This function does context filtering for `DemographicProfile` or `GeoVector` instances. In other words, it plays a large role in filtering data to display.

Specification:

```
context_filter(input_instances, args_context, args_pop_filter, gv=False)
```

For `DemographicProfiles`, it's most commonly used like this:

```
d = initialize_database()
dpi_instances = d['demographicprofiles']
dpi_instances = context_filter(dpi_instances, args.context, args.pop_filter)
```

This gets us a list of `DemographicProfiles` filtered by context.

##### `get_n`

This function does processing for the optional argument `-n`, which determines the number of data rows to display.

Specification:

```
get_n(args_n, default=15)
```

Normally, it's called like this:

```
n = get_n(args.n)
```

Then, constrain the output list of data instances with list splices. For example:

```
for sl in sls[:n]:
    print(sl_print_row(sl))
```

Above, sls contains the final list of `DemographicProfile` instances for superlatives.

#### Data display methods

| Data type | Command |
|-----------|---------|
| GeoVectors | `compare_geovectors` |
| `DemographicProfiles` | `get_dp` |
| Superlatives & Antisuperlatives | `superlatives` |

#### Typical algorithm for data display

geodata makes it easy to manipulate data instances for useful output. The general algorithm is as follows:

* Load the data
* Filter the data
* Display the data

Command line arguments are obtained with [`argparse`](https://docs.python.org/3/library/argparse.html) and the `args` object. See bottom portion of file.

##### Loading data

Most data display methods will use:

```
d = initialize_database()
data_instances = d[DATA_INTERFACE_TYPE]
```

For example:

```
d = initialize_database()
dpi_instances = d['demographicprofiles']
```

##### Filtering data

The `context_filter` function is useful for filtering by context and group.

```
dpi_instances = context_filter(dpi_instances, args.context, args.pop_filter)
```

Other than that, the Python built-in functions [`filter`](https://docs.python.org/3/library/functions.html#filter) and [`sorted`](https://docs.python.org/3/library/functions.html#sorted) can be used for determine what data is to be displayed.

##### Displaying the data

geodata currently uses print helper functions (like `sl_print_line`) for display rows of data while iterating through lists of data instances.

### Database.py

See [[#Data product creation]]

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