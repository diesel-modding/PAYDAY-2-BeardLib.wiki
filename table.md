Updated for version 3.38
This page is missing information about table.search, table.script_merge, and table.custom_insert.

#  table
Bunch of functions useful when dealing with tables.
This class uses a period not a colon so you'd write it as table.func

## Functions
|Function|Return Type|Description
|--|--|--|
|merge(Table base_table, Table new_table)|Table|Merges the two passed tables. For example: `table.merge({[1] = true, [2] = "test"}, {[2] = "no test", [3] = false})` will return `{[1] = true, [2] = "no test", [3] = false}`
|careful_merge(Table base_tbl, Table  new_table)|Table|Same as `merge` but reads for "type_name" value in tables to not merge these types of tables (Example, MenuUI items use this to not merge with each other)|
|map_indices(Table base_table)|Table|Packs all indices (Not keys!) into a table|
|add(Table t, Table items)|Table|Adds the items from the table items to the end of t. If the index of the item in items already exists in t it will be inserted to the end, if it doesn't, it will be placed at the same index.|
|add_merge(Table t, Table items)|Table|Like merge but instead of setting everything as keys, if the key is a number it will insert it to the table instead|
|search(Table tbl, String search_term)|

### Other
|Function|Description
|--|--|
|remove_key(Table tbl, String/Number key)|Removes a key or an index (unlike table.remove). Checks if the index is not higher of the table's size|
|delete_value(Table tbl, Any value)|Like table delete but can remove any value even if it's in a key (instead of only index)
|custom_insert(Table tbl, Table add_tbl, String/Number pos_phrase)||
|script_merge(Table base_tbl, Table new_tbl)|Goes through the table `new_tbl` and attempts to do a dynamic merge with `base_tbl`. Intended for use with script file merging. <br>Tables in new_tbl can have a parameter called search which will be used to search for a table following the information detailed in that string, which the table will be merged with.<br>This follows this structure `META;PARAM='VALUE'`. META should be the meta of the table you are trying to find, with "PARAM='VALUE'" being a parameter with a certain value that should be used to find the correct table. The parameter checks can be chained, split by ;. This search string can be done to get child tables by separating search terms with a forward slash.<br>Tables can also have a parameter called `insert` which cannot be used alongside search. This is used to allow positioning of the table depending on other tables. If insert is a number, that number is used as the index for inserting. If it is a string that string is used to place it.<br>This follows this format `PLACEMENT:SEARCH_TERM`, with PLACEMENT being how it is placed relative to the searched table found from `SEARCH_TERM`. The possible options for PLACEMENT are 'before' or 'after'.<br>If neither `search` or `insert` are defined in a table, the table will be inserted at the end of the encompassing table.<br>Additionally you can search for values too. This is done by writing = after `VALUE`