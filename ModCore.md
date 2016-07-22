# Config parameters
* `name` The name of the mod to be used for logging, defaults to 'Err:MOD_DIRECTORY' where MOD_DIRECTORY is the directory name of the mod.
* `global_key` The global key of the mod, if the key doesn't exist in the global table, then the mod will be declared globally with that key.

# Functions

## ModCore:init(config_path, load_modules, post_init)
* `config_path` The path to the xml config for the mod.
* `load_modules` Bool that determines if modules should be automatically loaded on instantiation of ModCore
* `post_init` Bool that determines if modules should automatically have their post_init function called once they have been loaded.

## ModCore:post_init(ignore_modules)

Calls the post init on all the modules used by the mod. Should only be called if `post_init` passed to init/new is false.
* `ignore_modules` A table containing the names of any modules that you wish to not post initialize at that point in time.

## ModCore:init_modules()

Initializes all the modules that have been defined by the mod. Calling this is only necessary when `load_modules` passed to init/new is false.

## ModCore:GetRealFilePath(path, lookup_tbl)

Returns a version of the passed string `path` with patterns such as '$variable$' being corrected to the value of the variable with that key in the `lookup_tbl`.

* `lookup_tbl` The table to use as a lookup for found variables, defaults to the ModCore table
