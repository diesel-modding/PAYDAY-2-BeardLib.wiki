EnvironmentData is a class which inherits the class [ScriptData](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ScriptData) so everything in `ScriptData` also applies here. The functions here are all in reference to ScriptData files with the extension `environment`.

BeardLib has a default instantiation of this class under `BeardLib.ScriptData.Environment`. So this should be used as the object to call these functions on, unless you are creating your own instantiation of this class.

'path' will be mentioned throughout this page. This is a string of the _meta's (and the name of the parameter if the path is referencing a parameter).
For Example:
```lua
"_meta": "sky_orientation",
"1": {
    "_meta": "param",
    "key": "rotation",
    "value": 0.0
}
```
Will have a path of "sky_orientation/rotation"

# Functions

## EnvironmentData:AddParamMod(ModID, paramPath, newValue)

This function will add a new modification of a parameter in the Environment file modified by the mod of ID `ModID`.
* `ModID` is the ID of a registered mod that this parameter mod should be added to.
* `paramPath` is the string representation of the parameters 'path' that should be modified.
* `newValue` is the value that the parameter of path `paramPath` should be modified to have.

The parameter value is added to the table `ParamMods` in the mod with ID `ModID`, which you create immediately with your param mods when you create your mod.

### Example
```lua
EnvironmentData:AddParamMod("TestMod", "others/sun_ray_color", Vector3(0.7, 0.5, 0.5))
```
This will modify the "sun_ray_color" parameter in the Environment File that "TestMod" is modifying to have the value of "Vector3(0.7, 0.5, 0.5)".

## EnvironmentData:AddParamMods(ModID, params)

This function will add multiple parameter mods. Similar to `AddParamMod` except `params` is a table of parameter mods in the format of:
```lua
{
    [paramPath] = newValue
}
```

## EnvironmentData:AddNewGroup(ModID, groupPath, data)

This function will a new 'group' of parameters with data `data` to the Environment file that the mod of ID `ModID` modifies with the path `groupPath`.
* `ModID` The ID of the mod that you wish to add this modification to.
* `groupPath` This is the path that the group should be created at.
* `data` The initial data that should be in the created group. Must include a `_meta` parameter

The parameter value is added to the table `NewGroups` in the mod with ID `ModID`, which you create immediately with your param mods when you create your mod.

## EnvironmentData:AddNewParam(ModID, groupPath, name, value)

This function will create a new parameter to the environment file modified by mod with ID `ModID` in the group of path `groupPath` with the name `name` and the value `value`.
* `ModID` is the ID of the mod you wish to add this new parameter to
* `groupPath` is the path of the group the parameter should be added to
* `name` the name of the new parameter
* `value` the value of the new parameter

The parameter value is added to the table `NewGroups` in the mod with ID `ModID`, which you create immediately with your param mods when you create your mod.