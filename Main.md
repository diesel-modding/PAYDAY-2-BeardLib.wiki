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

Will create a panel that allows text input with the parameters `params`. Should only be used when a menu is active, as it hooks into the node gui.
* `params` table of parameters for the input panel
* `params : value` string which is the starting text of the input panel.
* `params : title` string to display as the title of the input panel
* `params : callback` function to be called upon a successful 
* `params : back_callback` function to be called upon closing/cancelling the input

## BeardLib:LoadScriptDataModFromJson(path)

Will read the json file passed with path `path` and will parse it to the necessary ScriptData processors. Indexes of ScriptData mods tables in the main table should have the same name as the corresponding ScriptData class under `BeardLib.ScriptData`. This function is used by BeardLib to load mods in the 'BeardLibJsonMods' folder in the root directory of Payday.
* `path` string filepath of the json file to load.

## BeardLib:ReplaceScriptData(replacementPath, typ, path, extension, prevent_get)

This function will completely replace a script_data file that the game attempts to get with your own file. Should use the [ScriptData Create Mods Hook](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ScriptData#beardlibcreatescriptdatamods) to call this function.
* `replacementPath` string file path of your file with the data to be used with the replacement
* `typ` the format your file is in. Options are "json", "xml", "custom_xml", "generic_xml" and "binary"
* `path` string representation of the filepath of the script data file you want to replace. (Doesn't include extension)
* `extension` string representation of the extension of the script data file you wish to replace.
* `prevent_get` bool that determines if the original script_data function should be called when getting the data. Allows for 'creating' script data files that don't exist in the game instead of replacing an existing one.

## BeardLib:GetSubValues(tbl, key)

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

Designed for use when creating MultiChoice buttons, so you can have a table with tables that have various information for the option and then use this function to just get the variable like `title` for example so the multichoice item works correctly.

## BeardLib:GetTypeDataFrom(file, typ)

returns a table with the data from the file handle `file` from the type `typ` into a lua table.
* `file` file handle for the file you wish to convert from
* `typ` string type of the files data. Options are "json", "xml", "custom_xml", "generic_xml" and "binary"

## BeardLib:GetTypeDataTo(data, typ)

returns data in the form of the type `typ` from the lua table `data`.
* `data` lua table to convert
* `typ` string type you wish to convert into. Options are "json", "xml", "custom_xml", "generic_xml" and "binary"

# Others

## (table) BeardLib.NewEnvData

A table which contains new variables which should be assigned to the active environment in all the viewports. Adding information to this should be in the form of a new table inside the NewEnvData table with the index of the key of the variables path.
Possible variables for the inserted data are:
* `value` the new value of the variable. If the variable is a `Vector3` then setting the variable `vtype`(in your param table) to "x", "y" or "z" will only set that particular section of the Vector.
* `save` bool which determines if the new value should be saved. (Used for the saving on the Environment Editor, so shouldn't normally be used)
* `path` string of the path of the variable (used for saving, so not needed unless save = true)

## (table) BeardLib.script_data_paths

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

## (Folder) BeardLibJsonMods

This folder will be created on first startup and any file present in the folder will be attempted to be loaded as a json mod on startup.