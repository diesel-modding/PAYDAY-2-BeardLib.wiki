# JSON Functions

## json.custom_encode(tbl)

This is a variation of the default json encoder that comes bundled with BLT. This version of the encoder will output with proper formatting and can write data such as `Vector3`, `Color`, etc. It also doesn't have the issue where it saves an empty table as '[]', which would error when decode was attempted.

## json.custom_decode(tbl)

Similar to the [custom_encode function](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Main#jsoncustom_encodetbl) it is a variation of the default json decoder that comes bundled with BLT. This decoder will parse `Vector3`, `Color` etc and will attempt to do conversions for the json ScriptData output created from the DieselScriptTool.

# General Functions

## table.merge(base_table, new_table)

This function will merge the two passed tables.
For example:
```lua
table.merge({ [1] = true, [2] = "test" }, { [2] = "no test", [3] = false })
```
will return
```lua
{
    [1] = true,
    [2] = "no test",
    [3] = false
}
```

## table.add(t, items)

Adds the items from the table `items` to the end of `t`. If the index of the item in `items` already exists in `t` it will be inserted to the end, if it doesn't, it will be placed at the same index.

## table.script_merge(base_tbl, new_tbl)

Goes through the table `new_tbl` and attempts to do a dynamic merge with `base_tbl`. Intended for use with script file merging. The merging follows a certain algorithm as described below:

Tables in `new_tbl` can have a parameter called `search` which will be used to search for a table following the information detailed in that string, which the table will be merged with.

This follows this structure `META;PARAM='VALUE'`. META should be the meta of the table you are trying to find, with "PARAM='VALUE'" being a parameter with a certain value that should be used to find the correct table. The parameter checks can be chained, split by `;`. This search string can be done to get child tables by separating search terms with a `/`

Tables can also have a parameter called `insert` which cannot be used alongside search. This is used to allow positioning of the table depending on other tables. If insert is a number, that number is used as the index for inserting. If it is a string that string is used to place it.

This follows this format `PLACEMENT:SEARCH_TERM`, with `PLACEMENT` being how it is placed relative to the searched table found from `SEARCH_TERM`. The possible options for `PLACEMENT` are 'before' or 'after'.

If neither `search` or `insert` are defined in a table, the table will be inserted at the end of the encompassing table.

Examples of this merging can be found [here](https://github.com/GreatBigBushyBeard/PAYDAY-2-PDTH-Hud/tree/master/mods/PDTH%20Hud/ScriptData)

## string.key(str)

Will return the key of the Idstring representation of the passed string `str`.
Example:
```lua
string.key("test")

local str = "test"
str:key()
```
Both forms will return the same result.

## BeardLib:ReplaceScriptData(replacementPath, typ, path, extension, options)

This function will completely replace a script_data file or merge with the existing one when the game attempts to get the file. If the specified path and extension to replace doesn't currently exist, BeardLib will fake the addition of the file, preventing the game's call for obtaining script_data to prevent crashes.

* `replacementPath` string file path of your file with the data to be used with the replacement
* `typ` the format your file is in. Options are "json", "xml", "custom_xml", "generic_xml" and "binary"
* `path` string representation of the filepath of the script data file you want to replace. (Doesn't include extension)
* `extension` string representation of the extension of the script data file you wish to replace.
* `options` table that includes the options that should be used with the script replacement.
* `options:merge_mode` determines how the script data will be merged with the existing one. Possible values are `script_merge`, `merge` and `add`, all using the table functions documented above.
* `options:use_clbk` Callback which returns a bool that determines if the file modification should be used

## BeardLib.Utils:GetSubValues(tbl, key)

Example:
```lua
BeardLib:GetSubValues({
    [1] = {test = false, test2 = "this wont come through"},
    [2] = {test = true, test3 = "this also wont come through"}
}, "test")
```
will return table:
```lua
{
    [1] = false,
    [2] = true
}
```

Designed for use when creating MultiChoice buttons, so you can have a table with tables that have various information for the option and then use this function to just get the variable like `title` for example so the MultiChoice item works correctly.

## BeardLib.Utils:normalize_string_value(value)

Returns the object value from a string representation of the value

* `value` string representation of the value. Supports Vector3, Rotation, Color and callback

## BeardLib.Utils:StringToTable(global_tbl_name, global_tbl)

Returns a table obtained from a specified string and starting table.

* `global_tbl_name` The string path to the table relative to `global_tbl`
* `global_tbl` The starting table, defaults to `_G`

## BeardLib.Utils:RemoveAllSubTables(table)

Returns the table `table` with all sub tables removed

## BeardLib.Utils:RemoveAllNumberIndexes(table, shallow)

Returns the table `table` with all children with number indexes removed.

* `shallow` bool that determines if the removal should be shallow or deep

## BeardLib.Utils:RemoveNonNumberIndexes(table)

Returns the table `table` with all values with string indexes removed

## BeardLib.Utils:UrlEncode(str)

Returns a string version of the passed `str` which is encoded for urls

## BeardLib.Utils.Path:GetDirectory(path)

Returns the containing directory path of the passed `path`

## BeardLib.Utils.Path:GetFileName(str)

Returns the file or folder name from the passed path `str`

## BeardLib.Utils.Path:GetFileNameWithoutExtension(str)

Returns the file name from the passed path `str` without an extension

## BeardLib.Utils.Path:Normalize(str)

Returns a normalized version of the path `str`. Currently cleans the separators to all be '/'

## BeardLib.Utils.Path:Combine(start, ...)

Returns a normalized and combined version of the passed paths. Starting with `start` and adding the passed `...`

# Others

## (table) BeardLib.definitions.script_data_paths

Table which contains tables of data that should be used for the shortcuts in the ScriptData converter.
Possible variables:
* `path` path of the folder that should be used. (Using / instead of \ and should include a / at the end)
* `name` title to be displayed in the menu.

## (Hook) BeardLibPreProcessScriptData

This is the hook that is first called when the game attempts to get some ScriptData. This hook is usually used by the classes such as 'EnvironmentData' to process any mods that may be present.

## (Hook) BeardLibProcessScriptData

This hook should be used if you are processing the data in a particular way that the classes do not provide.

## (Hook) GameSetupPauseUpdate

This hook is called when the 'paused_update' is called in the GameSetup, so this can be used to update things when the game is paused, who would've though.

## (Folder) Maps

This folder will be created on first startup and any folder present in it will be attempted to be loaded as a map. The sub-folders should contain a 'main.xml' file which is structured as a [module config]()
