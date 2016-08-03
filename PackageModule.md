# Module Definition

The module is inherited from [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase). So base parameters can be found there.

The main purpose of this module is to emulate a 'package' that the game normally uses to load assets for various purposes (such as levels). Everything in PackageManager should support your 'added' package, except the PackageManager:package function.

## Module name

The name of the module you use as the meta of the module definition is 'Package' or 'PackageModule' if `_force_search` is set to true in the module definition.

## XML Structure
```xml
<Package id directory>
    <extension path force load reload unload/>
</Package>
```

#### `<Package id directory>`
* `id` The id/path of the package which is used when it is being called to be loaded, unloaded etc
* `directory` string directory/path relative to the mods directory which contains all files to be added

#### `<extension path force load reload unload/>`
See: [AddFilesModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/AddFilesModule)

## Example

This example is what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)

```xml
<Package id="packages/my_test_package" directory="mod_assets">
    <texture path="guis/textures/my_texture"/>
</AddFiles>
```

For this example you would have your custom texture like this:
mods/MyMod/mod_assets/guis/textures/my_texture.texture

And you could load the package by doing PackageManager:load("packages/my_test_package")

If you are using this module in a BLT mod.

# Functions

## PackageModule:Load()

This function will is used to add/load all the assets defined in the package. This is usually called by the PackageManager:load function.

## PackageModule:Unload()

This will remove all the added files from the game's database. This is usually called by the PackageManager:unload function

## PackageModule:loaded()

Returns a value that determines if the package has been 'loaded'. This is usually called by PackageManager:loaded
