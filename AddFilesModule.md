# Module Definition

The module is inherited from [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase). So base parameters can be found there.

## Module name

The name of the module you use as the meta of the module definition is 'AddFiles' or 'AddFilesModule' if `_force_search` is set to true in the module definition.

## Main parameters

* `directory` string directory/path relative to the mods directory which contains all files to be added

## Child nodes

Any child nodes/tables of the main module definition will be attempted to be loaded as file additions.

The meta of the table/node determines the extension or type of the file being added.

### Parameters
* `path` string which is the path of the file you wish to add (WITHOUT EXTENSION), relative to your mod's directory and the directory you may or may not have specified in the main node.[REQUIRED]
* `force` bool that determines if the file should be forced to be added even if a file with the extension and path is already in the database. This should be used if you wish to overwrite an existing file.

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

# Functions

## AddFilesModule:Load()

This is called normally by the module's init function, this is what adds all the files to the game that have been defined in the module definition.

## AddFilesModule:Unload()

This will remove all the added files from the game's database. This is only called by default if the AddFilesModule has been added through the [LevelModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/LevelModule)
