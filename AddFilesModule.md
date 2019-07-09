# Module Definition
Updated for version 3.37.

The module inherits [BasicModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/BasicModuleBase). 
All parameters and functions of this class are inherited by the module.

## Module name

The name of the module you use as the meta of the module definition is 'AddFiles' or 'AddFilesModule' if `_force_search` is set to true in the module definition.

## XML Structure
```xml
<AddFiles directory force_all use_clbk>
    <extension path force load reload unload/>
</AddFiles>
```

### `<AddFiles directory use_clbk ...>`
|Parameter|Type|Description|
|--|--|--|
|directory|String|directory/path relative to the mods directory which contains all files to be added|
|use_clbk|String|Pointer to a function which may return a value that determines if the AddFiles should be loaded|
|unload_on_restart|Boolean|Determines whether to unload files when the game is restarted|

### `<extension path force load reload unload .../>`
|Parameter|Type|Description|
|--|--|--|
|extension|String|The extension/type of the file you are adding|
|path|String|Path of the file you wish to add (WITHOUT EXTENSION), relative to your mod's directory and the directory you may or may not have specified in the main node.[REQUIRED]|
|force|Boolean|Determines if the file should be forced to be added even if a file with the extension and path is already in the database. This should be used if you wish to overwrite an existing file|
|force_if_not_loaded|Boolean|Sort of like `force` but checks if the file is not loaded in the **memory**|
|load|Boolean|Determines if the file should be loaded through dyn_resource as soon as it is available|
|unload|Boolean|Determines if the file should be unloaded when the AddFilesModule is unloaded. [DEFAULT: true]|
|reload|Boolean|Determines if the file should be called with PackageManager:reload after it has been added|
|include_all|Boolean|Handy value that that is used when loading units. It will automatically add the model, object, material_config, textures (path+_df and path+_nm) and sequence_manager. Remember that this is used when loading files of type unit. Additionally, it will add for you the cooked_physics file without even needing to add it to your assets|
|include_most|Boolean|Like `include_all` but doesn't include the sequence_manager. Not every unit uses sequence_managers.
|include_default|Boolean|Like `include_all` but includes model, object and material_config. And adds the cooked physics for you without needing to add it to your assets.
|include_textures|Boolean|Like `include_all` but includes the textures only.
|include_sequence|Boolean|Like `include_all` but includes the sequence_manager only.
|include_cooked_physics|Boolean|Like `include_all` but includes only **your** cooked_physics (while `include_all` or `include_default` will load a dummy cooked_physics)
|full_path|String|Allows you to define a full path instead of automatic path that is constructed from the `directory` value|

## `<add ...>`
*Allows you to categorize your added files. Useful when you add a few units and want to keep track of the dependencies of the unit. Used in custom levels' add.xml.*

**Has the same parameters as <AddFiles ...> and accepts files**.

**Note:** custom levels' add.xml use `path` and `type` parameter in their `<add>`. This is only used by the editor.
You can categorize them with comments.

## Types
*Any file that exists in the game can be added through AddFiles. It doesn't mean all will load but most do.*
### Does not need `load=true`:
*The files either don't need load at all (like textures). Or, are loaded automatically by BeardLib when they are used* 
* texture/dds/png/tga
* bik/movie
* unit
* object
* material_config
* sequence_manager
* cooked_physics
* effect (supposed to load by itself, if it doesn't work you can still try load=true)
* environment
* mission
* continent
* world
* any scriptdata

### Needs `load=true`:
* font
* scene

### Untested
* merged_font
* strings

## Example

This example is what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)

```xml
<AddFiles directory="mod_assets">
    <texture path="guis/textures/my_texture"/>
</AddFiles>
```
For this example you would have your custom texture like this:
mods/MyMod/mod_assets/guis/textures/my_texture.texture

If you are using this module in a BLT mod.

**Example of using `<add>`**
```xml
<AddFiles directory="mod_assets">
    <texture path="guis/textures/my_texture"/>
    <add>
        <movie path="path/to/movie"/>
        <unit path="path/to/unit"/>
    </add>
</AddFiles>
```


## Functions
|Function|Description|
|--|--|--|
|Load()|This is called normally by the module's init function, this is what adds all the files to the game that have been defined in the module definition|
|Unload()|This will remove all the added files from the game's database. This is only called by default if the AddFilesModule has been added through the [LevelModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/LevelModule)|