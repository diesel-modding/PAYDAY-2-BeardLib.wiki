EnvironmentData is a class which inherits the class [ScriptData](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ScriptData) so everything in `ScriptData` also applies here. The functions here are all in reference to ScriptData files with the extension `environment`.

# Functions

## EnvironmentData:AddParamMod(ModID, paramPath, newValue)

This function will add a new modification of a parameter in the Environment file modified by the mod of ID `ModID`.
* `ModID` is the ID of a registered mod that this parameter mod should be added to
* `paramPath` is the string representation of the parameters 'path' that should be modified
* `newValue` is the value that the parameter of path `paramPath` should be modified to have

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