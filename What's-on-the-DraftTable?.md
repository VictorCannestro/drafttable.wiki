## Extensions to Core Features

### `DraftTable` functionality
- [ ] Ability to split one column into multiple columns within the same table (_additive_ & _destructive_ action) 

### `Column` functionality
- [x] Add `firstValue()` and `lastValue()` convenience methods for columns
- [x] Ability to split one column into a table of multiple columns (_additive_ & _destructive_ action) 

### Output
- [x] Pretty Printing
     - [x] Basic functionality
     - [x] Add max limit to `prettyPrint()` displayed strings in a given column
     - [ ] Address special characters defect - produces misaligned output 
- [x] Export to JSON
- [x] Export to CSV
- [x] Descriptive statistics via the [Apache Commons Mathematics Library](https://commons.apache.org/proper/commons-math/)
- [x] Table Structure summary

### Aggregation
- [ ] [Frequency Tables](https://libguides.library.kent.edu/SPSS/FrequenciesCategorical)
- [ ] [Cross Tabs output](https://libguides.library.kent.edu/SPSS/Crosstabs)
#### "Group By" support
- [x] Column "Group By" support (`ColumnGrouping`)
- [ ] `DraftTable` "Group By" support (`TableGrouping`)


## CI Pipeline, Packaging, and Distribution
- [ ] Standardize the `build.gradle` with best practices 
- [ ] Establish versioning strategy
- [ ] Establish package publish 
- [ ] Set up GitHub Actions CI Pipeline


## Features on the Table
- [ ] Improved CSV support (more delimiter formats, give more power to users to customize and define their own readers/writers etc.)
- [ ] Create table from remote CSV data via URI (e.g., GitHub raw CSV link)
- [ ] Possible integration with [Tribuo](https://github.com/oracle/tribuo) for ML support