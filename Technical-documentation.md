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

Data is contained in either `DemographicProfile` instances (see [#DemographicProfile.py] or `GeoVector` instances (see [#GeoVector.py]).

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
d = initalize_database()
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
| GeoVectors| `compare_geovectors` |
| `DemographicProfiles` | `get_dp` |
| Superlatives & Antisuperlatives | `superlatives` |