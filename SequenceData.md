ContinentData is a class which inherits the class [ScriptData](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ScriptData) so everything in `ScriptData` also applies here. The functions here are all in reference to ScriptData files with the extension `sequence_manager`.

BeardLib has a default instantiation of this class under `BeardLib.ScriptData.Sequence`. So this should be used as the object to call these functions on, unless you are creating your own instantiation of this class.

# Functions

## SequenceData:AddSequenceMod(ModID, SequenceName, data)

This function will add a sequence modification of the sequence with name `SequenceName` to the mod with ID `ModID` with the data `data`.
* `ModID` the ID of the mod that the modification should be added to.
* `SequenceName` the name of the sequence that should be modified
* `data` is a lua table which contains the data which should be merged with the sequence, overwriting any variables that overlap.

The sequence mod is added to the table `SequenceMods` in the data of the mod of ID `ModID`. This table can be included on mod creation if you would like to skip using this function.

### Optional data variables
Variables that can be included in the `data` table
* `NewElements`  this is a table that can be included to add table elements to the sequence. Tables in the `NewElements` with a number index will be inserted at the end of the existing tables with number indexes. If it has a string index it will attempt to insert it and will overwrite any variable with the same index.

Example:
```lua
NewElements = {
    [1] = { 
        _meta = "material",
        name = "'mtr_drill'",
        texture = "'units/gui/gui_color_use_df'",
        search_render_template = "'generic:CONTOUR:DIFFUSE_TEXTURE:NORMALMAP'",
        multiple_objects = true
    }
}
```
If the maximum number index in the sequence is '9' then the table with the index of '1' in this example will have the index of '10' in the sequence.

* `ElementMods` this table can be included to find tables in the sequence with a certain name and merge the variables that it contains.

Example:
```lua
ElementMods = {
    ["'g_drill'"] = {enabled = true}
}
```
This will modify the table with name "'g_drill'" to have the variable `enabled` have the value of `true`

## SequenceData:AddSequence(ModID, data)

This function will add a sequence to the sequence_manager file that the mod of ID `ModID` modifies.
* `ModID` is the ID of the mod which you want to add this modification to
* `data` this is a lua table which will be inserted as a sequence. Must include the base paramaters of a sequence such as '_meta'

The new sequence is added to the table `NewSequences` in the data of the mod of ID `ModID`. This table can be included on mod creation if you would like to skip using this function.