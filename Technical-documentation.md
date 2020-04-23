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

This file parses arguments (using the official Python library [`argparse`](https://docs.python.org/3/library/argparse.html).