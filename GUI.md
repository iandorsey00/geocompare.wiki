Once geodata has been [set up](../Setup), execute

```
> python geodata/gui.py
```

to start the GUI. A screenshot of the GUI is available at [[Home]].

### Main interface

You will be presented with an interface with two parts, a top and bottom. On top, you can enter either the exact [`display_label`](Argument-types#display_labels-geography-names) of a geography and then press Go (or just hit Enter), or you can enter a geographic name and press Search if you don't know your geography's `display_label`. If you enter an incorrect `display_label`, there will be a message box stating no geographies can be found.

On the bottom, there various options for displaying extreme values, that is the geographies that rank highest and lowest for a particular [comp](Argument-types#comps--components-compounds-and-their-categories) (type of data). There are various options to display only geographies with another geography, or filter by comp values.

### Windows

The `DemographicProfile` window displays data about a specific geography. You can click on the HV and LV buttons displayed next to the data to see extreme values for the whole country for that data type. On the bottom, you can click two buttons to see closest geographies and closest [GeoVectors](Commands#geovectors). In each of these windows, you can click DP for each geography to display its `DemographicProfile`.

### Features to be added in the future

* More control over what extreme values, closest geographies, and GeoVectors are displayed after clicking on HV, LV, Show closest geographies, and Show GeoVectors buttons within the windows.