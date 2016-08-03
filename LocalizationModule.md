# Module Definition

The module is inherited from [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase). So base parameters can be found there.

## Module name

The name of the module you use as the meta of the module definition is 'Localization' or 'LocalizationModule' if `_force_search` is set to true in the module definition.

## XML Structure

```xml
<Localization directory default>
    <loc language file/>
</Localization>
```

#### `<Localization directory default>`
* `directory` string directory/path relative to the mods directory which contains all of the localization files you are referencing. [OPTIONAL]
* `default` string filename which is the default localization file if the game's language does not have an appropriate localization file in your xml definition

#### `<loc language file/>`
* `localization` meta, can be either `localization` or `loc`
* `file` string which is the filename of the localization file relative to the ModPath (and `directory` if specified).
* `language` string representation of the language that this localization file is for

## Example

This example is what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)

```xml
<Localization directory="Localization" default="english.txt">
    <loc file="english.txt" language="english"/>
    <loc file="russian.txt" language="russian"/>
</Classes>
```

For this example your class like this:
`mods/MyMod/Localization/english.txt` and `mods/MyMod/Localization/russian.txt`. If you are using this module in a BLT mod.

# Functions

## LocalizationModule:RegisterHooks()

This is called normally by the module's init function, this is what registers the hooks for the loading of the appropriate localization file.
