# Module Definition

The module is inherited from [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase). So base parameters can be found there.

## Module name

The name of the module you use as the meta of the module definition is 'ScriptMods' or 'ScriptReplacementsModule' if `_force_search` is set to true in the module definition.

## XML Structure

```xml
<ScriptMods directory>
    <mod file type target_path target_type>
        <options ...>
            ...
        </options>
    </mod>
    ... mod ...
</ScriptMods>
```

#### `<ScriptMods directory>`
* `directory` string directory/path relative to the mods directory which contains all the script data mods being referenced. [OPTIONAL]

#### `<mod file type target_path target_type>`
* `file` string which is the filename of the script data file relative to the Mod directory and the directory defined in the main node if it was specified.
* `type` The script data type of the file you are using for replacement/mod. E.g. custom_xml, generic_xml, binary etc
* `target_path` The path of the script data file you are modifying
* `target_type` The extension/type of the script data file you are modifying

#### `<options ...> ...`
* `...` options for the script data replacement, as defined [here](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Main-Utils#beardlibreplacescriptdatareplacementpath-typ-path-extension-options)

#### `... mod ...`
Addition script mods defined as 'mod' nodes

## Example

This example is what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)

```xml
<ScriptMods directory="scriptdata">
    <mod file="start_menu.xml" type="custom_xml" target_path="gamedata/menus/start_menu" target_type="menu"/>
<ScriptMods/>
```

For this example your script mod would be like this:
`mods/MyMod/scriptdata/start_menu.xml`. If you are using this module in a BLT mod.
