# Module Definition

The module is inherited from [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase). So base parameters can be found there.

## Module name

The name of the module you use as the meta of the module definition is 'Hooks' or 'HooksModule' if `_force_search` is set to true in the module definition.

## XML Structure

```xml
<Hooks directory>
    <hook type file source_file use_clbk/>
</Hooks>
```

#### `<Hooks directory>`
* `directory` string directory/path relative to the mods directory which contains all the hooked. [OPTIONAL]

#### `<hook type file source_file use_clbk/>`
* `source_file` The path of the lua source file you wish to hook to. [REQ]
* `file` string which is the filepath of the file that is hooking to the `source_file` [REQ]
* `type` The type of hook. If this is set to `pre` then the hook will be called before the source_file is loaded, otherwise it will be called after.
* `use_clbk` A string pointer to a function which may return a value that determines if the hook file should be loaded.

## Example

This example is what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)

```xml
<Hooks directory="Hooks">
    <hook file="Setup.lua" source_file="lib/setups/setup" use_clbk="self.setup_hook_enabled"/>
</Hooks>
```
And if you are using the use_clbk, have something like this:
```lua
MyMod = MyMod or class(ModCore)
...
function MyMod:setup_hook_enabled()
    return true
end
```

For this example your hook file like this:
`mods/MyMod/Hooks/Setup.lua`.
If you are using this module in a BLT mod.

# Functions

## HooksModule:Load()

This is called normally by the module's init function, this is what registers the hooks from your module definition.
