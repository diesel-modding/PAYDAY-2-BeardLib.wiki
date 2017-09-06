# Module Definition

The module is inherited from [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase). So base parameters can be found there.

The purpose of this module is to provide updating of a mod or a mods assets. This module supports the use of the 'MenuModule' for including configuration and force updating for the mod/assets.

## Module name

The name of the module you use as the meta of the module definition is 'AssetUpdates' or 'ModAssetsModule' if `_force_search` is set to true in the module definition.

## XML Structure

```xml
<AssetUpdates id provider use_local_dir use_local_path folder_name version_file>
    <custom_provider update_func download_file_func version_api_url download_info_url download_api_url/>
    <folder_name>
        <value_node value/>
        ...
    </folder_name>
</AssetUpdates>
```

#### `<AssetUpdates id provider install_directory use_local_dir use_local_path folder_name version version_file important is_standalone>`
* `id` The id of the mod on the server
* `provider` The provider of updates for the mod/assets. Currently implemented is 'lastbullet'
* `install_directory` The directory that contains the folder for the mod
* `use_local_path` Boolean that determines if the folder of the mod should be used as the folder that is being updated
* `use_local_dir` Boolean that determines if the location of the mod should be used as the installation directory
* `folder_name` string or table that is the folder name(s) that are being updated
* `version`(optional) The current version of the mod, every time you update the mod you should increase the version number for example, from 1.11 to 1.12, just make sure the number is larger than the older one
* `version_file`(optional) The version file which is used to determine the current version of the mod. Defaults to InstallDirectory/FirstFolderName/version.txt. To assign this you can do it as just a path relative to the InstallDirectory
* `important` If the bool is set to true every time the mod will receive an update the game will notify the user by a dialog(by default the user will only see that the mods manager has mods that need updating and can mostly ignore it) 
* `is_standalone`(defaults to true) This bool is mostly used for custom maps where users can download them by joining a game. However, this shouldn't apply to all mods due to some mods needing assets/code which means the map cannot run without these important assets/code, setting is_standalone to false will disable it and users will simply disconnect from the server if they don't have the map
## Example

This example is what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)

```xml
<AssetUpdates id="16212" provider="modworkshop" use_local_dir="true" use_local_path="true"/>
```

Where id is the unique identifier on Modworkshop. So this example will update the directory of the mod with the mod with id '16212'. To change the version on LastBullet set the value of the option 'version' to a valid number.

# Functions

## ModAssetsModule:GetMainInstallDir()
Returns the path of the primary installation directory for the mod. i.e. The directory that contains that `version` file

## ModAssetsModule:CheckVersion(force)
* `force` Bool that determines if the version of the mod/assets should be forced to be updated, ignoring the setting of the user for auto checking the updates

## ModAssetsModule:BuildMenu(node)
* `node` Parent node for the sub_menu that allows configuration/force updating of the mod/assets

## ModAssetsModule:InitializeNode(node)
* `node` Parent node for the items that allows configuration/force updating of the mod/assets.
