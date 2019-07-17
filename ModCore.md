Updated for version 3.38.

This page is incomplete.

# Config/XML parameters
|Parameter|Type|Description|
|--|--|--|
|name|String|Optional name of the mod to be used for logging. Defaults to the folder name of the mod|
|global_key|String|Optional global key for the mod class. If it doesn't exist already it will create the global|
|priority|Number|A number that determines the priority of the mod. Similiarly to BLT's priority, the higher it is the earlier the mod will load|
|min_lib_ver|Float|Minimum version of BeardLib that the mod can load in. If your mod uses a new feature that can cause issues/crashes in older versions, use this!
|core_class|String|Path to the core class. If no class will be returned it will use ModCore as the class. If you have set a global key you can use that global key to add functions to your ModCore class. See in functions for the currently available functions|
|load_first|Table|A table of strings of which modules to load first|
|no_disabled_updates|Boolean|Determines if the mod should not be updatable when disabled by an error|
|notify_about_version|Boolean|Determines if BeardLib should notify the user if they are running an older version of BeardLib that does not work with the mod. Defaults to true|
|post_init|String|Path/name of the function that should be called after ModCore's `PostInit` function. If you're using core_class read about the `Init` function instead!
|ignored_modules|Table|A table of modules that should be ignored. Highly specific use cases where you want to postpone the initialization of some modules|

# Functions
|Function|Description|
|--|--|
|init(String config_path, Boolean load_modules)|The init function of the class. If the mod isn't disabled it will load the config file <ul><li>`config_path` The path to the xml config for the mod<li>`load_modules` Determines if modules should be automatically loaded on instantiation of ModCore <ul>|
PostInit()|Post init of the mod. In this stage many modules get fully loaded.
InitModules()|Initializes all the modules that have been defined by the mod. Calling this is only necessary when `load_modules` passed to init/new is false|
GetRealFilePath(String path, Table lookup_tbl)|Returns a version of the passed string `path` with patterns such as '$variable$' being corrected to the value of the variable with that key in the `lookup_tbl` `lookup_tbl` The table to use as a lookup for found variables, defaults to the ModCore table|

## `core_class` functions
Functions to be used by `core_class` functions.
Just create the functions in the class inside core_class.

|Function|Description|
|--|--|
|Init()|The function where you should write the initialzaition code for your mod. This is called after the modules get post initialized|
|PreInit()|A function called earlier than `Init` this is before the modules get post initialized|
|PreInitModules()|The earliest point. Before modules are even initalized. Use this function to check for errors before the mod fully loads using `ModError`.

## Additional tips for core_class
If you need an update function you can add one using BeardLib:AddUpdater(String id, Function clbk, Boolean paused) and remove it using RemoveUpdater(String id).

# Template
Download template here: https://github.com/Luffyyy/BeardLib-Templates/BLT%20Mod%20template