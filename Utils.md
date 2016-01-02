# JSON Functions

## json.custom_encode(tbl)

This is a variation of the default json encoder that comes bundled with BLT. This version of the encoder will output with proper formatting and can write data such as `Vector3`, `Color`, etc. It also doesn't have the issue where it saves an empty table as '[]', which would error when decode was attempted.

## json.custom_decode(tbl)

Similar to the custom_encode it is a variation of the default json decoder that comes bundled with BLT. This decoder will parse `Vector3`, `Color` etc and will attempt to do conversions for the json ScriptData output created from the DieselScriptTool.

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

## string.key(str)

Will return the key of the Idstring representation of the passed string.
Example:
```lua
string.key("test")

local str = "test"
str:key()
```
Both forms will return the same result.

## BeardLib:CreateInputPanel(params)

Will create a panel that allows text input with the parameters `params`.
* `params` table of parameters for the input panel
* `params : value` string which is the starting text of the input panel.
* `params : title` string to display as the title of the input panel
* `params : callback` function to be called upon a successful 
* `params : back_callback` function to be called upon closing/cancelling the input

## BeardLib:LoadScriptDataModFromJson(path)

Will read the json file passed with path `path` and will parse it to the necessary ScriptData processors. Indexes of ScriptData mods tables in the main table should have the same name as the corresponding ScriptData class under `BeardLib.ScriptData`. This function is used by BeardLib to load mods in the 'BeardLibJsonMods' folder in the root directory of Payday.
* `path` string filepath of the json file to load.

## BeardLib:ReplaceScriptData(replacementPath, typ, path, extension, prevent_get)

This function will completely replace a script_data file that the game attempts to get with your own file.
* `replacementPath` string file path of your file with the data to be used with the replacement
* `typ` the format your file is in. Options are "json", "xml", "custom_xml", "generic_xml" and "binary"
* `path` string representation of the filepath of the script data file you want to replace. (Doesn't include extension)
* `extension` string representation of the extension of the script data file you wish to replace.
* `prevent_get` bool that determines if the original script_data function should be called when getting the data. Allows for 'creating' script data files that don't exist in the game instead of replacing an existing one.

## BeardLib:GetSubValues(tbl, key)

Example:
```lua
BeardLib:GetSubValues({
    [1] = {test = false},
    [2] = {test = true}
}, "test")
```
will return table:
```lua
{
    [1] = false,
    [2] = true
}
```

Designed for use when creating MultiChoice buttons, so you can have a table with tables that have various information for the option and then use this function to just get the variable like `title` for example so the multichoice item works correctly.

## BeardLib:GetTypeDataFrom(file, typ)

returns a table with the data from the file handle `file` from the type `typ` into a lua table.
* `file` file handle for the file you wish to convert from
* `typ` string type of the files data. Options are "json", "xml", "custom_xml", "generic_xml" and "binary"

## BeardLib:GetTypeDataTo(data, typ)

returns data in the form of the type `typ` from the lua table `data`.
* `data` lua table to convert
* `typ` string type you wish to convert into. Options are "json", "xml", "custom_xml", "generic_xml" and "binary"

