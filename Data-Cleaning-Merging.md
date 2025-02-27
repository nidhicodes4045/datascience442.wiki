Cleaning and Wrangling:
Data wrangling and cleaning is the process of preparing your data for analysis. This includes standardizing columns, correcting structural misalignments, handling missing values, removing duplicate rows and columns, and validating the accuracy of values. Which were similar actions that we took before merging our two datasets.

Data Merging:
Since we wanted to reduce the time analyzing any potential data merging issues, we decided to clean our two datasets individually before merging them. This reduces the risk when merging on null and missing values. To make merging easier, we also decided to make a new column that would represent our unique key. This unique key combined, county and state, two non-unique columns that identified for each observation. We standardized this key by removing any whitespace and removing capitalization. Standardization was an important step in merging our datasets.
