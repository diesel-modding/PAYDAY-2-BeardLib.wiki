ContinentData is a class which inherits the class [ScriptData](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ScriptData) so everything in `ScriptData` also applies here. The functions here are all in reference to ScriptData files with the extension `continent`.

BeardLib has a default instantiation of this class under `BeardLib.ScriptData.Continent`. So this should be used as the object to call these functions on, unless you are creating your own instantiation of this class.

# Function

## ContinentData:AddUnitMod(ModID, UnitName, data)

This function will add a mod to a unit in the continent file modified by the mod with ID `ModID`.
* `ModID` the ID of the mod which this modification will be added to.
* `UnitName` the name_id parameter of the unit which you want to modify
* `data` the data which should be [merged](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Main#tablemergebase_table-new_table) with the unit_data of the unit with name_id `UnitName`

The Unit mod will be added to the table 'UnitMods' in the data of the mod before application. With the index `UnitName` which equals the table `data`. Which can be included at the creation of the mod.

## ContinentData:AddUnit(ModID, data)

This function will add a unit to the continent file modified by the mod with ID `ModID`.
* `ModID` the ID of the mod which this Unit will by added to.
* `data` the lua table which includes the data for the new unit

The new unit will be added to the table 'NewUnits' in the data of the mod before application. Which can be included at the creation of the mod.

### `data` parameters
* `continent` name of the continent that the unit is applied to
* `path` file path of the unit
* `name` name_id of the unit
* `position` position of the unit (in Vector3 form)
* `rotation` rotation of the unit (in Rotation form)
* `unit_id` unique number ID of the unit
* `merge_data` a table of data which will be [merged](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Main#tablemergebase_table-new_table) with the parameters of the unit. (Should be used for any variables that are not in the list above)

Example:
```lua
ContinentData:CreateMod({
    ID = "ContinentTest",
    file = "levels/narratives/classics/dinner/world/world"
})

ContinentData:AddUnit("ContinentTest", {
    path = "units/payday2/props/gen_prop_container/gen_prop_container",
    name = "test_unit",
    position = Vector3(-8422.57, 6421.82, 149),
    rotation = Rotation(0, 0, 0),
    unit_id = 66676,
    merge_data = {
        mesh_variation = "var_set_color_green",
    }
})
```
This example will add the unit 'units/payday2/props/gen_prop_container/gen_prop_container' to the middle of the main building in Slaughterhouse and will run the sequence 'var_set_color_green'.

## ContinentData:RemoveUnit(ModID, name)

This function will remove a particular unit from the continent file modified by the mod with ID `ModID`.
* `ModID` the ID of the mod this modification will be added to.
* `name` the name_id of the unit that should be removed from the continent file
