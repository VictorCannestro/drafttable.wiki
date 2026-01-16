## 1. Extensions to Core Features

### Annotations 
- [ ] Add `@Mappable` annotation to auto-generate an `asMap()` implementation in the style of Lombok

### `DraftTable` functionality
- [x] Ability to split one column into multiple columns within the same table (_additive_ & _destructive_ action) 
- [x] Add ability to name and rename the table
     - [x] Automatically assign table name the CSV filename (minus extension) when creating from CSV
- [ ] Rolling or windowed operations over 1+ rows

### `Column` functionality
- [x] Add `firstValue()` and `lastValue()` convenience methods for columns
- [x] Ability to split one column into a table of multiple columns (_additive_ & _destructive_ action) 
- [ ] Rolling or windowed operations over 1+ values

### Input
- [x] Improved CSV support (more delimiter formats, give more power to users to customize and define their own readers/writers etc.)
     - [x] Read from TSV and TXT file CSV derivations
     - [x] Create table from remote CSV data via URI (e.g., GitHub raw CSV link)'
- [x] Create table from a JSON or JSON array file via local or URI (e.g., GitHub raw JSON link)
- [x] Create table from an HTTP response (add capability to send HTTP GET request)
     - [x] URI builder support 
     - [x] Incorporate the [failsafe](https://github.com/failsafe-lib/failsafe) library for HTTP retry features 
- [ ] Native [GeoJSON](https://datatracker.ietf.org/doc/html/rfc7946) support
     - [ ] Built-in GeoJSON feature classes  
- [ ] Create table from Excel formats
- [ ] Create table from [Apache Parquet](https://parquet.apache.org/) file

### Output
- [x] Pretty Printing
     - [x] Basic functionality
     - [x] Add max limit to `prettyPrint()` displayed strings in a given column
- [x] Descriptive statistics via the [Apache Commons Mathematics Library](https://commons.apache.org/proper/commons-math/)
- [x] Table Structure summary
- [x] Export to JSON & JSON String
     - [x] Ability to export chunks to one or more files
- [x] Export to CSV and related delimited formats with customizable options
     - [x] Ability to export chunks to one or more files

### Aggregation
- [ ] [Frequency Tables](https://libguides.library.kent.edu/SPSS/FrequenciesCategorical)
- [ ] [Cross Tabs output](https://libguides.library.kent.edu/SPSS/Crosstabs)
#### "Group By" support
- [x] Associate column name with column aggregation table and printout
- [x] Column "Group By" support (`ColumnGrouping`)
- [ ] `DraftTable` "Group By" support (`TableGrouping`)


## 2. CI Pipeline, Packaging, and Distribution
- [x] Establish versioning strategy ([SemVer](https://semver.org/))
- [ ] Standardize the `build.gradle` with best practices 
- [ ] Set up GitHub Actions CI Pipeline
- [ ] Establish package publish to Maven Central or [Apache Maven](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry)
- [ ] Set up code coverage reporting
- [ ] Generate Javadoc and host with GitHub Pages. Link each high‑level feature (e.g., melt, groupBy) to runnable examples so devs can copy‑paste


## 3. Features on the Table
- [ ] Improve library testing by introducing the [PITest](https://pitest.org/) mutation testing tool
- [ ] Tutorial using [Tribuo](https://github.com/oracle/tribuo) for ML support
- [ ] Tutorial using GeoJson data for Geospatial Analysis
- [ ] Consider migrating from [OpenCSV](https://opencsv.sourceforge.net/) to [FastCSV](https://fastcsv.org/)