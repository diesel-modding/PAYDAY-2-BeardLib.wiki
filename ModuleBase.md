# XML Structure

```xml
<ModuleName file name post_init_clbk ...>
    ...
</ModuleName>
```
#### `<ModuleName file name post_init_clbk ...>`
* `ModuleName` The registered key or class name of the module.
* `file` String file path to an individual file which will be used as the module configuration.
* `name` [OPTIONAL] unique name which is used as the key when it is being placed in the mod's table. Only really required if you wish to have a different name than the Modules `type_name` or you have multiple of the same module.
* `post_init_clbk` Callback which is called when the post_init function is called.
* `...` Any additional parameters which are part of the child of this class

# Functions

## ModuleBase:init(core_mod, config)

* `core_mod` The mod table
* `config` A table which contains the module configuration

## ModuleBase:post_init()
