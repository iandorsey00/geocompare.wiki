Please contact me if you are having difficulties setting up geodata.

## Supported platforms

* Effective 2024, macOS is the primary supported platform.
* Prior to 2024, this program was developed on Windows. For this reason, it should run on Windows.
* This program should also run on Windows Subsystem for Linux and Linux within minimal modifications, if any. Before the GUI was developed, this program was developed on Windows Subsystem for Linux.

## Dependencies

* [pandas](https://pandas.pydata.org/)
* [geopy](https://geopy.readthedocs.io/en/stable/)
* [rapidfuzz](https://github.com/rhasspy/rapidfuzz) - Mostly used for search through display labels (place names).

## Procedure

This program doesn't include the required data files because they are too large. In order to use geodata, the user has to download the required files and place them in a directory of their choice, then generate the data products.

1. Clone the repository:

   ```
   $ git clone github.com/iandorsey00/geodata
   ```

   or (ssh)

   ```
   $ git clone git@github.com:iandorsey00/geodata
   ```

2. Create the `bin` subdirectory:

   ```
   $ cd geodata
   $ mkdir bin
   ```

3. Download the 2020 ACS summary file for all summary levels except tracts and block
   groups*, available
   [here from the U.S. Census Bureau](https://www2.census.gov/programs-surveys/acs/summary_file/2020/data/5_year_entire_sf/All_Geographies_Not_Tracts_Block_Groups.zip)
   (7.7 GB). After extracting all subfolders, move all
   the files from the subfolders to your data directory. If you are using Linux or macOS,
   you can extract all subfolders by `cd`ing into into the extracted downloaded folder and
   executing:

   ```
   for f in ./*.zip; do
      unzip "$f" -d .
   done
   ```

   Move all these extracted files to your data directory. These
   files are geodata's primary source for data. You could execute:

   ```
   rm ./*.zip
   mv ./* /path/to/your/data/dir/
   ```

   *geodata may work for ACS summary files for other years. I have most
   recently tested it with the 2020 ACS files and 2023 gazetteer files.

4. Download the ACS 5-year sequence table number lookup file, available
   [here from the U.S. Census Bureau](https://www2.census.gov/programs-surveys/acs/summary_file/2020/documentation/user_tools/ACS_5yr_Seq_Table_Number_Lookup.txt)
   (1.6 MB). Place it in your data directory. This contains table metadata.

5. Download the following 2023 gazetteer files:

    * [ZCTAs](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2023_Gazetteer/2023_Gaz_zcta_national.zip)
    (1.0 MB)
    * [Places](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2023_Gazetteer/2023_Gaz_place_national.zip)
    (1.2 MB)
    * [Counties](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2023_Gazetteer/2023_Gaz_counties_national.zip)
    (<1.0 MB)
    * [Core-based statistical areas](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2023_Gazetteer/2023_Gaz_cbsa_national.zip)
    (<1.0 MB)
    * [Urban areas](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2023_Gazetteer/2023_Gaz_ua_national.zip)
    (<1.0 MB)
    
    ZCTAs stand for "Zip Code Tabulation Areas."

    These files contains geographic data, such as land area and geographic
    coordinates. Extract them and place them in your data directory. Some
    files may need to be converted to UTF-8.

6. Place the following *custom* gazetteer files in your data directory:

    * `data/2019_Gaz_state_national.txt`

    Though one of the goals of geodata is to rely on unmodified data files, the U.S.
    Census Bureau currently does not have a geographic information file for
    states. This being the case, I have no choice but to ship a custom gazetteer
    file with geodata.

7. This project depends on [pandas](https://pandas.pydata.org/),
   [rapidfuzz](https://github.com/rhasspy/rapidfuzz), and
   [geopy](https://geopy.readthedocs.io/en/stable/). rapidfuzz also depends
   on [pybind11](https://github.com/pybind/pybind11). Install these first. One
   way to do so is by executing:

        $ pip3 install pandas rapidfuzz geopy pybind11

8. Now, execute

        $ python geodata/cli.py createdb /path/to/data/dir/

    This will generate geodata's data products. On my system, generating the
    database and the data products takes about one minute.

### Notes

* When constructing the database, there will be many notes displayed regarding
GeoVectors that couldn't be created due to insufficient data. This is normal;
many small places in the U.S. don't have enough data available for GeoVectors to
be constructed.
