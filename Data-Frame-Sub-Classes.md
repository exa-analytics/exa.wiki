# DataFrame SubClasses

There is an emerging consensus that we should have three well-defined sub-classed data frames that are no longer multi-indexed. The three data frames are outlined as follows:

1. DataFrame          -- Like a pandas.DataFrame that enforces minimum index and column requirements
2. Updater            -- Like a pandas.SparseDataFrame that is used to update a DataFrame
3. ManyToManyRelation -- A two column DataFrame which provides a many-to-many foreign key mapping of related DataFrames

The first item on the list is the only class used in the public API and for most intents and purposes acts as a pandas.DataFrame. The Updater DataFrame will contain essentially sparse metadata about fully populated DataFrames. It is useful in the case where a new DataFrame of specific utility has a large overlap with an existing DataFrame that contains a full set of data. The ManyToManyRelation DataFrame stores indices corresponding to two different DataFrames that are in some way related. In this way, we achieve a consistent framework for relational data within our DataFrame classes that we get out of our actual relational tables. 

To stress again; the Updater and ManyToManyRelation are internal DataFrames that should not be a part of the public API. The Updater exists for the convenience of storing less fully populated DataFrames that are heavily related. The ManyToManyRelation exists to relate any number of rows between two existing DataFrames. 
