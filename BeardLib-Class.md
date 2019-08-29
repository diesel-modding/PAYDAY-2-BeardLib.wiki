Updated for version 3.38.
# BeardLib class
Contains a few useful functions.

## Functions
The BeardLib class inherits most of the functions found in [ModCore](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/ModCore#functions)

### Usable functions
|Function|Description|
|--|--|
|AddUpdater(String id, Function clbk, Boolean paused)|Adds an updater which is called after the update function is called. `id` being the ID of your updater, `clbk` is the function/callback, and `paused` determines if the updater should run when paused|
|RemoveUpdater(String id)|Removes updater with id `id`|
|CallOnNextUpdate(Function func, Boolean only_unpaused, Boolean only_paused)|Adds a function to be called in the next update. After it's called once it won't be called again unless you run this again. `only_unpaused` determines if the function should only run in unpaused state and `only_paused` is the opposite of it. If both `only_paused` and `only_unpaused` are not defined the function will run in both|
|RegisterModule(String key, Table module)|Registers a module with `key` which is the type_name of the module and `module` is the class/table of it. Unlike frameworks you must define this one if you create a module not using [MoudlesModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/ModulesModule).
|GetPath()|Returns the path of BeardLib. Should always be "mods/BeardLib"|

### Core functions
These functions are automatically called by BeardLib. Therefore, there's no point in calling them.

|Function|Description|
|--|--|
|Init()|The initialization function of BeardLib|
|LoadClasses()|Loads BeardLib's classes located in /Classes which are defined from the Config.xml|
|LoadModules()|Loads BeardLib's modules by getting all files in /Modules|
|LoadLocalization()|Loads the localization files from /Localization adds them to a LocalizationModule afterwards|
|Update(Number t, Number dt)|The update function for BeardLib|
|PausedUpdate(Number t, Number dt)|The update function that runs when the game is paused for BeardLib|
|RegisterTweak()|Adds the mod global value and mod DLC to the tweakdata|
|RegisterFramework(String name, Table clss)|Adds a framework class to the framweworks list (Called automatically even if you create a custom framework). Though, in extreme cases you may need to use it|