The data products used by each command are available once they they have been serialized by [pickle](https://docs.python.org/3/library/pickle.html) to `/bin/default.geodata`.

## `DemographicProfiles`

    usage: geodata view dp [-h] display_label

    View a DemographicProfile.

    positional arguments:
      display_label  the exact place name

    optional arguments:
      -h, --help     show this help message and exit

*Note: `view` above can be abbreviated as `v`*

For information about `display_label`s, see [[Argument types]].

---

View a standarized demographic profile for any place in the United States. For
example:

```
$ python3 geodata v dp "San Francisco city, California"
---------------------------------------------------------------------
 San Francisco city, California
 San Francisco County
---------------------------------------------------------------------
 GEOGRAPHY
 Land area                                                 46.9 sqmi 
 POPULATION
 Total population                                            870,044 
 Population density                                    18,549.9/sqmi 
   Race
     White alone                             406,538           46.7% 
       Not Hispanic or Latino                353,670           40.6% 
     Black alone                              45,402            5.2% 
     Asian alone                             297,667           34.2% 
     Other                                   120,437           13.8% 
   Hispanic or Latino (of any race)
     Hispanic or Latino                      132,651           15.2% 
 EDUCATION
 Total population 25 years and older         689,551           79.3% 
   Bachelor's degree or higher               394,004           57.1% 
   Graduate degree or higher                 157,411           22.8% 
 INCOME
 Per capita income                                           $64,157 
 Median household income                                    $104,552 
 HOUSING
 Median year unit built                                         1942 
 Median rooms                                                    4.1 
 Median value                                             $1,009,500 
 Median rent                                                  $1,734 
---------------------------------------------------------------------
```

Note that the percentages within the race subcategory might not add up to
exactly 100 percent due to rounding. Also, because Hispanic or Latino origin
is considered a seperate category from race, adding them to race categories
will most likely *not* result in a sum of 100 percent.

### `GeoVector`s

Standard usage (`geodata view gv`):

    usage: geodata view gv [-h] [-p POP_FILTER] [-c CONTEXT] [-n N] display_label

    View GeoVectors nearest to a GeoVector.

    positional arguments:
      display_label         the exact place name

    optional arguments:
      -h, --help            show this help message and exit
      -p POP_FILTER, --pop_filter POP_FILTER
                            filter by population
      -c CONTEXT, --context CONTEXT
                            state to compare with
      -n N                  number of rows to display

Usage for appearance mode (`geodata view gva`):

    usage: geodata view gva [-h] [-p POP_FILTER] [-c CONTEXT] [-n N] display_label

    View GeoVectors nearest to a GeoVector [appearance mode]

    positional arguments:
      display_label         the exact place name

    optional arguments:
      -h, --help            show this help message and exit
      -p POP_FILTER, --pop_filter POP_FILTER
                            filter by population
      -c CONTEXT, --context CONTEXT
                            state to compare with
      -n N                  number of rows to display

*Note: `view` above can be abbreviated as `v`*

For information about `pop_filter`s, `context`s, and `display_label`s, see
[[Argument types]].

---

Some examples of usage:

    $ python3 geodata v gv "Cupertino city, California" -p 20000 -c ny:nassau
    The most demographically similar geographies are:

    ---------------------------------------------------------------------------------------------------------
     Geography                                County               PDN PCI WHT BLK ASN HPL BDH GDH  Distance
    ---------------------------------------------------------------------------------------------------------
     Garden City village, New York            Nassau County        100 100  52  51  44  51  79  90  15.11
     Plainview CDP, New York                  Nassau County        100  91  49  30  56  51  73  83  16.43
     Rockville Centre village, New York       Nassau County        100  92  51  56  37  54  71  82  20.09
     Long Beach city, New York                Nassau County        100  80  50  57  46  55  66  74  28.04
     North Bellmore CDP, New York             Nassau County        100  77  52  50  52  53  65  72  30.13
     Massapequa CDP, New York                 Nassau County        100  79  53  27  24  51  64  67  32.52
     Oceanside CDP, New York                  Nassau County        100  75  53  50  32  54  65  70  33.74
     East Meadow CDP, New York                Nassau County        100  68  43  57  55  56  60  65  38.91
     West Hempstead CDP, New York             Nassau County        100  67  41  63  51  60  61  66  39.78
     Glen Cove city, New York                 Nassau County        100  67  39  59  51  63  60  65  39.93
     Hicksville CDP, New York                 Nassau County        100  67  38  52  62  55  59  60  40.37
     Levittown CDP, New York                  Nassau County        100  68  50  50  52  57  57  60  40.77
     Valley Stream village, New York          Nassau County        100  65  25  82  56  60  60  64  42.43
     Baldwin CDP, New York                    Nassau County        100  64  29  93  49  62  60  61  45.13
     Franklin Square CDP, New York            Nassau County        100  61  43  51  54  60  57  58  46.45
    ---------------------------------------------------------------------------------------------------------

    $ python3 geodata v gva "Sunnyvale city, California" -c counties+nj
    The most demographically similar geographies are:

    -------------------------------------------------------------------------------------
     Geography                                County               PDN PCI MYS  Distance
    -------------------------------------------------------------------------------------
     Morris County, New Jersey                                     100  85  42  8.94
     Somerset County, New Jersey                                   100  83  53  12.21
     Monmouth County, New Jersey                                   100  77  46  16.0
     Burlington County, New Jersey                                 100  68  50  25.32
     Bergen County, New Jersey                                     100  76  26  26.25
     Mercer County, New Jersey                                     100  69  32  27.78
     Middlesex County, New Jersey                                  100  64  44  29.07
     Gloucester County, New Jersey                                 100  64  52  29.61
     Ocean County, New Jersey                                      100  60  53  33.73
     Union County, New Jersey                                      100  66  24  34.83
     Camden County, New Jersey                                     100  59  36  35.44
     Hudson County, New Jersey                                     100  64  25  35.81
     Atlantic County, New Jersey                                    98  56  49  37.18
     Cape May County, New Jersey                                    77  64  51  37.35
     Essex County, New Jersey                                      100  63  22  38.42
    -------------------------------------------------------------------------------------

Column header descriptions for standard mode:

* `GEOGRAPHY` – The name of the geography, i.e. the `display_label`
* `COUNTY` – The name(s) of the county/ies containing the geography (if
applicable)
* `PDN` – The score for the `population_density` compound
* `PCI` – The score for the `per_capita_income` compound
* `WHT` – The score for the `white_alone` compound
* `BLK` – The score for the `black_alone` compound
* `ASN` – The score for the `asian_alone` compound
* `HPL` – The score for the `hispanic_or_latino` compound
* `BDH` – The score for the `bachelors_degree_or_higher` compound
* `GDH` – The score for the `graduate_degree_or_higher` compound
* `DISTANCE` – The distance from the target place vector to the one displayed
on that row

For appearance mode, there is one column header not displayed above:

* `MYS` – The score for the `median_year_structure_built` component

`GeoVector`s model places as multidimensional vectors with their components
being scores of 0 to 100. Each component represents a demographic characteristic
of a place, and the conversion of each component's raw information to its score
involves the median and standard deviation for that component. Most often, 0 is
scored as 0, the median value for that component is scored as 50, and three
standard deviations above the median is scored as 100.

The most useful thing about `GeoVector`s and their components is that
their components can be used to find the
[Euclidean distance](https://en.wikipedia.org/wiki/Euclidean_distance) between
them. This distance represents how demographically similar two places are –
the closer the distance, the more demographically similar the two places.

### The `GeoVector` score calculation method in detail

The calculation method for `GeoVector` scores for each subcomponent is usually
as follows:

* If the raw data is equal to zero, the score is zero.
* If the raw data is between zero and the median, it is equal to its proportion
  with the median times 50. In simple terms, we are giving the score a
  proportional value between 0 and 50, with 0 representing 0 and 50 representing
  the median.
* If the raw data is at the median, the score will be 50.
* If the raw data is between the median and three standard deviations above the
  median, its score will be 50 plus the proportion above the median with two
  standard deviations times 50. In simple terms, we are give the score a
  proportional value between 50 and 100, with 50 representing the median and
  100 representing two standard deviations above the median.
* If the raw data is at or above three standard deviations above the median,
  the score will be 100.

### Standard mode

The aim of a standard `GeoVector` is to calculate the general demographic
similarity of two areas. Standard `GeoVector`s are made up of the following
components:

* The population density component,
* The income component,
* The race component, which is made up of four subcomponents:
  * The proportion of the population which is White alone (25%),
  * The proportion of the population which is Black alone (25%),
  * The proportion of the population which is Asian alone (25%),
  * The proportion of the population which is Hispanic or Latino alone (25%),
    and
* The education component, which is made up of two subcomponents:
  * The proportion of those 25 years and older who have a Bachelor's degree or
    higher (50%), and
  * The proportion of those 25 years and older who have a graduate degree or
    higher (50%).

### Appearance mode

The aim of appearance mode is to calculate how similar two areas appear.
`GeoVector`s are made up of the following components in appearance mode:

* The population density component,
* The income component, and
* The median year structure built component. This is the year for which the
  median house was built in the place. For this component, 1939 is treated as
  0 because the U.S. Census Bureau doesn't record median year structure built
  values before 1939.

## Other features

### Superlatives and antisuperlatives

Usage for superlatives:

    usage: geodata view sl [-h] [-d DATA_TYPE] [-p POP_FILTER] [-c CONTEXT] [-n N]
                          comp

    View places that rank highest with regard to a certain characteristic.

    positional arguments:
      comp             the comp that you want to rank

    optional arguments:
      -h, --help            show this help message and exit
      -d DATA_TYPE, --data_type DATA_TYPE
                            c: component; cc: compound
      -p POP_FILTER, --pop_filter POP_FILTER
                            filter by population
      -c CONTEXT, --context CONTEXT
                            use geographies within state
      -n N                  number of rows to display

Usage for antisuperlatives:

    usage: geodata view asl [-h] [-d DATA_TYPE] [-p POP_FILTER] [-c CONTEXT]
                            [-n N]
                            comp

    View places that rank lowest with regard to a certain characteristic.

    positional arguments:
      comp             the comp that you want to rank

    optional arguments:
      -h, --help            show this help message and exit
      -d DATA_TYPE, --data_type DATA_TYPE
                            c: component; cc: compound
      -p POP_FILTER, --pop_filter POP_FILTER
                            filter by population
      -c CONTEXT, --context CONTEXT
                            use geographies within state
      -n N                  number of rows to display

*Note: `view` above can be abbreviated as `v`*

For information about `pop_filter`s and `context`s, see *Argument types*.

---

Superlatives and antisuperlatives allow you to get the geographies with the
highest or lowest values of a certain demographic characteristic. For example:

    $ python3 geodata v sl per_capita_income -p 50000 -c p+
    -----------------------------------------------------------------------------------------
     Place                                             Total population    Per capita income
    -----------------------------------------------------------------------------------------
     Bethesda CDP, Maryland                                      62,448              $95,165
     Newport Beach city, California                              86,280              $90,042
     Palo Alto city, California                                  67,019              $89,205
     Hoboken city, New Jersey                                    53,211              $86,413
     Mountain View city, California                              80,993              $73,924
     Santa Monica city, California                               92,078              $72,280
     Edina city, Minnesota                                       51,136              $71,090
     Newton city, Massachusetts                                  88,660              $69,859
     Arlington CDP, Virginia                                    231,803              $69,051
     Brookline CDP, Massachusetts                                59,234              $68,025
     Cupertino city, California                                  60,614              $67,888
     Sammamish city, Washington                                  64,049              $66,076
     Pleasanton city, California                                 80,847              $64,504
     San Francisco city, California                             870,044              $64,157
     Bellevue city, Washington                                  142,242              $63,115
    -----------------------------------------------------------------------------------------

Use the `comp` argument to specify the demographic component or compound
you want to rank.

Specify whether to rank by a component or compound with the optional `DATA_TYPE`
argument; some data are available as both components and compounds, and others
are only available as one or the other. In most cases, users will not need
to specify a `DATA_TYPE`. By default, compounds are used, unless there isn't for
the `comp` entered, in which case a component will be used.

See *Comps – Components and compounds* in *Argument types*.

See below for an example of use with a `context` (see *Argument types*).

    $ python3 geodata view sl median_year_structure_built -c ny
    -----------------------------------------------------------------------------------------
     Geography in New York                             Total population Median year unit bui
    -----------------------------------------------------------------------------------------
     Merritt Park CDP, New York                                   1,776                 2006
     Livonia Center CDP, New York                                   330                 2002
     Northville CDP, New York                                     1,455                 2002
     Fort Drum CDP, New York                                     13,109                 2000
     Kiryas Joel village, New York                               23,536                 1998
     New Square village, New York                                 8,133                 1997
     Calcium CDP, New York                                        3,841                 1996
     Kaser village, New York                                      5,179                 1996
     Monsey CDP, New York                                        22,073                 1994
     University at Buffalo CDP, New York                          6,173                 1994
     Manorville CDP, New York                                    14,405                 1992
     Milton CDP (Saratoga County), New York                       3,111                 1991
     Gordon Heights CDP, New York                                 3,667                 1990
     Plattsburgh West CDP, New York                               1,370                 1990
     West Hampton Dunes village, New York                            69                 1989
    -----------------------------------------------------------------------------------------

## CSV files (`tocsv`)

```
usage: geodata tocsv [-h] [-p POP_FILTER] [-c CONTEXT] [-n N] comps

Output data in CSV format

positional arguments:
  comps                 components or compounds to output

optional arguments:
  -h, --help            show this help message and exit
  -p POP_FILTER, --pop_filter POP_FILTER
                        filter by population
  -c CONTEXT, --context CONTEXT
                        group of geographies
  -n N                  number of rows to display
```

Usage examples:

```
python3 geodata tocsv "population :income :housing" -c places+ -p 100,000 > ../../Users/User/Desktop/out.csv
python3 geodata tocsv "population :race" -c cb+ > ~/out.csv
```

*Note: `tocsv` above can be aliased to `t`*

If you want to compare a very large number of geographies or want to perform
complex operations on data using spreadsheet software, use `tocsv`.

For the `comps` argument, you can specify one or more `comps` (data columns to
output). If you specify more than one, enclose them in quotes and seperate them
with spaces, as in the example above. You can also use a category as shorthand
for multiple comps. See *Comps – Components and compounds* in *Argument types*.

In most cases, the output of this command is redirected to a file with `>`. See
the examples above.

## Search (for display labels)

    usage: geodata search [-h] [-n N] query

    Search for a display label (place name)

    positional arguments:
      query       search query

    optional arguments:
      -h, --help  show this help message and exit
      -n N        number of results to display

*Note: `search` above can be abbreviated as `s`*

Search through display labels. If there is more than one word in your search
term, enclose `query` in quotation marks. For example:

    $ python3 geodata search "San Jose" -n 10
    --------------------------------------------------------------------
     Search results                                    Total population
    --------------------------------------------------------------------
     San Jose CDP, Arizona                                          589
     San Jose city, California                                1,026,658
     South San Jose Hills CDP, California                        20,593
     San Jose village, Illinois                                     670
     San Jose CDP (Rio Arriba County), New Mexico                   632
     San Jose CDP (San Miguel County), New Mexico                   217
     New Jersey                                               8,881,845
     San Carlos CDP, Arizona                                      4,247
     San Luis city, Arizona                                      32,279
     San Manuel CDP, Arizona                                      3,753
    --------------------------------------------------------------------

This function is very helpful if you can remember the name of the place but
don't know if it is a CDP, city, village, etc.