At this point in geodata's development, all data the program uses comes from the
[U.S. Census Bureau](https://www.census.gov/).

## Geographies

The U.S. Census Bureau differentiates geographies types like the entire country,
states, counties, and places by classifying them as summary levels. There are
many more summary levels than those just mentioned. A list of summary level
codes can be found [here](https://www.census.gov/programs-surveys/geography/technical-documentation/naming-convention/cartographic-boundary-file/carto-boundary-summary-level.html).
You might notice some odd summary level names like "State-County-County
Subdivision-Place/Remainder-Census Tract-Block Group-Block." The reason summary
levels like these exist is the place hierarchy is very complicated in the U.S.
All places belong to a single state, for example, but places can and do cross
county lines. This makes answering the questions "What county is this place
in" or "What X is in Y" more complicated.

When geodata only supported places in California, it relied on the rather
uncommon summary level `155` (State-Place-County) to represent the places.
State-Place-Counties include county identifiers but split cities that cross
county lines into parts fully contained within counties. Using this summary
level seemed feasable because only a few places in California cross county lines
(cities [never do](https://www.latimes.com/archives/la-xpm-1985-11-06-me-4679-story.html)).
Once national data became supported, however, I was forced to switch to summary
level `160` (State-Places) because many cities in the U.S. cross county lines
– Dallas, Texas, for examples, has parts of five counties within its city limits
and therefore maps to five different State-Place-Counties. Geo IDs from summary level `155`, however, are still being used to link cities with the counties that contain them.

## What are ZCTAs?

Zip Code Tabulation Areas (summary level `860`) are approximations of zip codes.
They were made because data for zip codes is commonly requested. Unfortunately,
zip codes are defined by the U.S. Postal Service as delivery routes, not
geographic areas, so there are cases where it isn't possible to precisely
represent them as such. See this
[article](https://web.archive.org/web/20050112111712/http://mcdc2.missouri.edu/webrepts/geography/ZIP.resources.html).
ZCTAs are the U.S. Census Bureau's best attempt to approximate zip codes as
geographic areas.

Because zip codes can be quite unwiedy, they are often difficult to group
together. As far as the Census Bureau is concerned, the only type of geography
they can be nested under is the entire U.S. That means they can even cross state
lines.

Zip codes can be complicated. Here are some other things you should know about
zip codes:

* Just because a zip code has a certain city/state designation (like NEW YORK
NY) doesn't mean all addresses with that zip code are in the place the
designation represents. There are even some rare cases when a zip code can
cover addresses in a whole different state.

* That being said, there is only one default city/state designation for all
addresses in a zip code. There might be others deemed acceptable by the USPS.
In that situation, all addresses in that zip code can use the acceptable
address, even though the zip code might be larger than the neighborhood
represented by the acceptable designation. Some example of acceptable and
unacceptable designations:

  * **90027** has a default designation of LOS ANGELES CA. The designations
  HOLLYWOOD CA and LOS FELIZ CA are considered unaccpetable by the USPS,
  even though 90027 is in parts of both those neighborhoods.

  * **77449** is the most populous ZCTA in the United States, with 122,814
  people as of the 2019 American Community Survey. It has default designation
  of KATY TX and an acceptable designation of PARK ROW TX, even though it doesn't
  seem to be within the borders of either of those places.

* The first three digits of all zip codes have geographic meaning. The first
digit refers to a group of states, and the first three digits represent
a sectional center facility. See Wikipedia:
[ZIP Code#By geography](https://en.wikipedia.org/wiki/ZIP_Code#By_geography).

* Areas covered by sectional center facilities (see above) can be approximated
by geographic areas. The last two digits, on the other hand, are often based on
the alphabetical order of the city/state designations. This is the reason why
two places with zip codes differing by just one digit are not necessarily
close to one another.

Other resources:

* [Wikipedia: ZIP Code](https://en.wikipedia.org/wiki/ZIP_Code)
* [Wikipedia: ZIP Code zones in the United States diagram](https://en.wikipedia.org/wiki/ZIP_Code#/media/File:ZIP_Code_zones.svg)
* [Internet Archive: Missouri Census Data Center article on zip codes](https://web.archive.org/web/20050112111712/http://mcdc2.missouri.edu/webrepts/geography/ZIP.resources.html)

## Summary files

A summary file is the collection data of data released by the census for a
certain year. There used to be only decennial census that occured once every
ten years, but there are now American Community Surveys that take place every
year. All summary files have data files and geography files.

For American Community Surveys, data files are organized into estimate files and
margin of error files. If you moved all 2018 ACS to your data directory, the
files that start with `e` are estimate files; the files that start with `m` are
margin of error files (currently, geodata doesn't scan margin of error files).

Data files don't have geographic information in them; there is no column in the
data files for the name of the geography. Data files only have `LOGRECNO`
(logical record number) columns that points to a particular row in the
geography files.

Geography files do have columns for the names of the geography, and a `LOGRECNO`
that makes it possible to join geography files to data files.

Unfortunately, the Census Bureau has so much data that it cannot include it all
in single data files. For this reason, it is forced to break up data files once
by state, then again by what it calls a sequence number. This also requires a
seperate file to map the tables and their line numbers to sequence numbers.

### More about data file organization

geodata currently scans over 200 data files when constructing its database.
(That database is then used to create the data products, then it is discarded.)
To obtain certain data for a certain geography, we need to know the `table_id`,
then the line number of the table. `table_id` and line number combinations
(which geodata calls `data_identifers`) are specified in `database.Database`.
From there, geodata uses `ACS_5yr_Seq_Table_Number_Lookup.csv` to determine the
sequence number and and positions (the index of the column inside the data file
for that sequence). Each sequence maps to one data file. Each table is wholly
contained inside one sequence and data file. geodata uses all this information
to determine where to obtain data for a certain `data_identifier`. More
documentation regarding the technical aspects of geodata will be written in the
future.

### Regarding geographic identifiers

Read the U.S. Census Bureau's
[article](https://www.census.gov/programs-surveys/geography/guidance/geo-identifiers.html)
on geographic identifiers.