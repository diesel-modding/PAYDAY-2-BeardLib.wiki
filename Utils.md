# JSON

## json.custom_encode(tbl)

This is a variation of the default json encoder that comes bundled with BLT. This version of the encoder will output with proper formatting and can write data such as `Vector3`, `Color`, etc. It also doesn't have the issue where it saves an empty table as '[]', which would error when decode was attempted.

## json.custom_decode(tbl)

Similar to the custom_encode it is a variation of the default json decoder that comes bundled with BLT. This decoder will parse `Vector3`, `Color` etc and will attempt to do conversions for the json ScriptData output created from the DieselScriptTool.

# General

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