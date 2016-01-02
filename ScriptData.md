ScriptData is the base class that is used by the classes such as EnvironmentData, SequenceData and ContinentData. This page will detail the base functions and how to use them which will also apply to the classes mentioned above that inherit these functions. On its own, this class will not function as the `ProcessScriptData` function is empty and should be modified by classes that inherit this class. This class should be instantiated using the method `ScriptData:new(ID)`, with `ID` being the unique ID of this instance of the class.

# Functions

## ScriptData:AddHooks()

This function is called by the constructor of the class, so it does not normally need to be called. However it is used to add the Hook which is used to take in incoming ScriptData. So modifying this in your own class should mean it includes the registration of the `BeardLibPreProcessScriptData`.


## ScriptData:ProcessScriptData(data, path, extension)

This is the function that the registered hook (Mentioned above) calls when it receives new Script Data.
* `data` is a lua table containing the data that has been taken in from the ScriptData file
* `path` is the Idstring representation of the filepath that is currently being processed (without extension)
* `extension` is the Idstring representation of the extension of the filepath that is currently being processed


## ScriptData:CreateMod(data)

This function is used to make new mods that modify ScriptData files. All the data for a mod can be passed along in this function if you don't want to use the seperate functions that add pieces of data to the mod.
* `data` is a lua table that contains data for the creation of the mod

### `data` Parameters

#### Required
* `ID` This is the ID of the mod that is being created, this must be unique
* `file` This is the string representation of the filepath of the ScriptData that you wish to modify
* `extension` This is the string representation of the extension of the ScriptData that you wish to modify. This parameter is optional if the class has a `_extension` parameter which means that it can only modify ScriptData of that extension

#### Optional
* `priority` This is a number that defines the priority of the mod, meaning that it will modify a file before another that has a lower priority. (Default is 0)
* `use_callback` This is a function which will be called at the application of a mod to determine if the mod should be applied or not. Function should return a boolean, true = apply mod, false = don't apply mod.

## ScriptData:IsModRegistered(ModID)

This function will return a boolean stating if a mod of a certain ID has been registered.
* `ModID` The ID of the mod that has been registered using `CreateMod`

## ScriptData:GetScriptDataMods(fileKey, extKey)

This will return a table containing a sorted (by priority) list of mods that modify the ScriptData file with the passed file path and extension
* `fileKey` This is the Idstring():key() representation of the file path that is modified by the mods you are looking for.
* `extKey` This is the Idstring():key() representation of the extension of the file path that is modified by the mods you are looking for. (Optional if class has a valid `_extension` parameter)

## ScriptData:ParseJsonData(section_data)

This function Registers a mod with the data taken from `section_data`.
* `section_data` This is a lua table that has mod data that should be taken from a json file

## ScriptData:WriteJsonData(ModID, save_path)

This function writes the data of the mod with ID `ModID` to a file with path `save_path` in a way that can be read by BeardLib's automatic JsonMod reader to register the mod.
* `ModID` Is the ID of the mod you wish to save
* `save_path` Is the string representation of the file you wish to save the data to. (Will overwrite existing data in the file and should include extension)

## ScriptData:GetMod(ModID)

This function will return the data of the mod with ID `ModID`
* `ModID` the ID of the mod you want to get.

# Hooks

## BeardLibCreateScriptDataMods

This hook is called with no parameters and should be used for the creation of ScriptData mods and adding data to them.