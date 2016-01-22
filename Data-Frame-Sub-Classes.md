# DataFrame SubClasses

There is an emerging consensus that we should have three well-defined sub-classed data frames that are no longer multi-indexed. The three data frames (are inherited from exa's base data frame classes and) are outlined as follows:

1. DataFrame          -- Like a pandas.DataFrame that enforces minimum index and column requirements
2. Updater            -- Like a pandas.SparseDataFrame that is used to update a DataFrame
3. ManyToManyRelation -- A two column DataFrame which provides a many-to-many foreign key mapping of related DataFrames

