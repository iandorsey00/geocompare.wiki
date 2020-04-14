## Comps – Components, compounds and their categories
Mandatory arguments of:

```
geodata sl    # Superlatives
geodata asl   # Antisuperlatives
geodata tocsv # To CSV
```

Comps specify which data to display. There are two different types of comps:
components and compounds.

*Components* are pulled straight from census data files.
`median_year_structure_built`, for example, is only available as a component.
*Compounds* are not available straight from the census data files; they are the
results of mathematical operations. For example, the census doesn't provide
information for `population_density`; the only way to get it is to divide the
population from the data files by the land area in the gazetteer file.

In simple terms, if you just want a raw number, such as the number of people
with a bachelor's degree or higher, you want a component. If you want a ratio or
percentage (such as the *percent* of people over age 25 with a bachelor's degree
or higher), you want a compound.

Components are represented in superlatives and antisuperlatives by the `c`
`DATA_TYPE`, and compounds are represented by the `cc` `DATA_TYPE`. A list of
valid `comp`s and their `DATA_TYPE`s are below:

| Comp | Description | Valid `DATA_TYPE`(s) |
|-------------|-------------|--------------------|
| `population` | Total population | `c` |
| `population_density` | Population density | `cc` |
| `land_area` | Land area (in square miles) | `c` |
| `white_alone` | White alone | `c` or `cc` |
| `white_alone_not_hispanic_or_latino` | White alone (not Hispanic or Latino) | `c` or `cc` |
| `black_alone` | Black alone | `c` or `cc` |
| `asian_alone` | Asian alone | `c` or `cc` |
| `other_race` | Other race | `c` or `cc` |
| `hispanic_or_latino` | Hispanic or Latino | `c` or `cc` |
| `population_25_years_and_older` | Total population 25 years and older | `c` or `cc` |
| `bachelors_degree_or_higher` | Bachelor's degree or higher | `c` or `cc` |
| `graduate_degree_or_higher` | Graduate degree or higher | `c` or `cc` |
| `per_capita_income` | Per capita income | `c` |
| `median_household_income` | Median household income | `c` |
| `median_year_structure_built` | Median year housing unit built | `c` |
| `median_rooms` | Median number of rooms for housing units | `c` |
| `median_value` | Median value of housing units | `c` |
| `median_rent` | Median rent of housing units | `c` |

Valid categories and their member comps are displayed below. In `tocsv`, you can
use a category as a shortcut for typing out multiple comps.

| Category | Member comps |
|----------|--------------|
| `:geography` | `land_area` |
| `:population` | `population`, `population_density` |
| `:race` | `white_alone`, `white_alone_not_hispanic_or_latino`, `black_alone`, `asian_alone`, `other_race`, `hispanic_or_latino` |
| `:education` | `population_25_years_and_older`, `bachelors_degree_or_higher`, `graduate_degree_or_higher` |
| `:income` | `per_capita_income`, `median_household_income` |
| `:housing` | `median_year_structure_built`, `median_rooms` `median_value`, `median_rent` |


## `context`s
Usage:

    -c CONTEXT
    --context CONTEXT

Optional arguments of:

    geodata view gv  # GeoVectors
    geodata view gva # GeoVectors [appearance mode]
    geodata view sl  # Superlatives
    geodata view asl # Antisuperlatives

Syntax:

    universe+
    universe+group
    group

`universe` syntax:

    states|s|counties|c|places|p|zctas|z|cbsas

`group` syntax for `states|s|counties|c|places|p`:

    st
    st:county

where `st` is the lowercase two-letter state abbreviation and `county` is the
name of the county, without spaces, in all lowercase letters, and without the
word "county."

`group` syntax for `zctas|z`:

    zcta_group

`zcta_group`s are simply the the starting digits of a ZCTA (Zip Code Tabulation
Area). For example, `-c zctas+9` means the group of all ZCTAs starting with the
digit 9. Similarly, `-c zctas+900` means the group of all ZCTAs starting with
the digits 900. You can specify as many digits as you want up to five, but
as far as I know, the fourth digit doesn't normally have any geographic meaning.
Five digits would specify a group consisting of a single ZCTA. For more
information about ZCTAs, see *Information about data from the U.S. Census
Bureau*.

---

A `context` specifies what geographies to work with. When comparing
`GeoVector`s, it specifies what geographies the target `GeoVectors` should be
compared against. When working with superlatives or antisuperlatives,
it specifies what geographies should be ranked.

### Universes

Universes specify *what type of geographies* to display.

Currently, there are five options for universes.

| Syntax | Alias | Name |
|--------|-------|------|
| `states+` | `s+` | States |
| `counties+` | `c+` | Counties |
| `places+` | `p+` | Places |
| `cbsas+` | `cb+` | Core-based statistical areas (Metro areas/micro areas) |
| `urbanareas+` | `u+` | Urban areas |

As you can see, universes must always be followed by a plus sign `+`.

### Groups

Groups specify *within what geography* to display results.

Currently, geographies can be grouped by state or by county. Some examples:

    -c ca

In this example, the context is the state of California.

    -c ca:losangeles
    -c wa:king
    -c va:fairfax

In these examples, the contexts are Los Angeles County, California; King County,
Washington; and Fairfax County, Virginia respectively.

#### Specifying both a universe and a group

You specify both a universe and a group for more control over the geographies
displayed. For example:

    -c counties+nv
    -c p+md:montgomery

These two examples means "counties in Nevada" and "places in Montgomery County,
Maryland, respectively.

## `display_label`s (geography names)

Mandatory and primary arguments of:

    geodata view dp  # DemographicProfiles
    geodata view gv  # GeoVectors
    geodata view gva # GeoVectors [appearance mode]

*Note: `view` above can be abbreviated as `v`*

---

`display_label`s must be enclosed in quotation marks, because they contain
spaces.

Simply put, the `display_label` is the name of the place. "Display label" is the
U.S. Census Bureau's official terminology for place names; see
[this article](https://www.census.gov/programs-surveys/geography/guidance/geo-identifiers.html).
If you are thinking of "New York, New York," you aren't too far off. But what
makes `display_label`s slightly more complicated is that you have to include the
geography type. Geography types are most commonly "city," "town," "village," or
"CDP." The geography type goes in between the place name and its comma. Some
examples are:

* New York city, New York
* Bethesda CDP, Maryland

A more formal syntax description would be:

    PLACE_NAME GEOGRAPHY_TYPE, FULLY_EXPANDED_STATE_NAME

Use the exact `display_label` to specify the target geography for
`DemographicProfiles` and `GeoVectors`. Searching will be supported in a
future version of geodata. A work around for this issue is to use
[Quickfacts](https://www.census.gov/quickfacts/fact/table/US/PST045219) or
[data.census.gov](https://data.census.gov/cedsci/) to find the string.

## `pop_filter`s (population filters)

Usage:

    -p POP_FILTER
    --pop_filter POP_FILTER

Optional arguments of:

    geodata view gv  # GeoVectors
    geodata view gva # GeoVectors [appearance mode]
    geodata view sl  # Superlatives
    geodata view asl # Antisuperlatives

---

Sometimes, we're only interested in places with a population over a certain
threshold, say 50,000. To filter for places with population of 50,000 or more,
specify that for `POP_FILTER` above. For example:

    -p 50,000
    -p 100000

will filter for geographies with populations over 50,000 and 100,000,
respectively.

### `N` (number of rows to be displayed)
Usage:

    -n N

Optional arguments of:

    geodata view gv  # GeoVectors
    geodata view gva # GeoVectors [appearance mode]
    geodata view sl  # Superlatives
    geodata view asl # Antisuperlatives
    geodata search   # Search

*Note: `view` above can be abbreviated as `v`*
*Note: `search` above can be abbreviated as `s`*

---

Set the number of rows to be displayed. The default is 15.