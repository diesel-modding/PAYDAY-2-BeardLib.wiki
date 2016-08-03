# Module Definition

The module is inherited from [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase). So base parameters can be found there.

## Module name

The name of the module you use as the meta of the module definition is 'Classes' or 'ClassesModule' if `_force_search` is set to true in the module definition.

## XML Structure

```xml
<Classes directory>
    <class file/>
</Classes>
```

#### `<Classes directory>`
* `directory` string directory/path relative to the mods directory which contains all the classes being used. [OPTIONAL]

#### `<class file/>`
* `file` string which is the filename of the class relative to the Mod directory and the directory defined in the main node if it was specified.

## Example

This example is what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)

```xml
<Classes directory="Classes">
    <class file="my_class.lua"/>
</Classes>
```

For this example your class like this:
`mods/MyMod/Classes/my_class.lua`. If you are using this module in a BLT mod.

# Functions

## ClassesModule:Load()

This is called normally by the module's init function, this is what loads all the classes.
