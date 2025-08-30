## Extension Features on the Map

### `DraftTable` functionality
- [x] Derive 1 new column from 1 column (_additive_) 
- [x] Derive 1 new column from 2 columns (_additive_) 
- [x] Melt 2 columns into 1 new column (_destructive_) 
- [x] Gather all columns into 1 column (_destructive_) 
- [x] Gather strict subset of columns into 1 column (_destructive_) 
- [ ] Ability to split one column into multiple columns within the same table (_additive_ & _destructive_ action) 

### `Column` functionality
- [x] Add `firstValue()` and `lastValue()` convenience methods for columns
- [ ] Ability to split one column into a table of multiple columns (_additive_ & _destructive_ action) 

### Output
- [x] Pretty Printing
     - [x] Basic functionality
     - [x] Add max limit to `prettyPrint()` displayed strings in a given column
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


## Features on the Table
- [ ] Improved CSV support (more delimiter formats, give more power to users to customize and define their own readers/writers etc.)
- [ ] Create table from remote CSV data via URI (e.g., GitHub raw CSV link)
- [ ] Integration with Tribuo for ML support