# XML Structure

```xml
<table name global_key>
    <ModuleName name _force_search ... />
</table>
```

#### `<table name global_key>`
See [ModCore](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModCore) for the parameters in the root table of the xml.

#### `<ModuleName name _force_search ... />`
Most modules will use [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase) as a base so all values and functions this has, the other modules will have. You should read this before dealing with other modules.

* `ModuleName` The registered key of the module or the name of the class
* `_force_search` Bool that determines if the global table should be searched to find the class with the name `ModuleName` if that name was not registered with BeardLib.


If you would like to see a full example see: [mod template](https://github.com/ModWorkshop/BeardLib-Templates/tree/master/BLT-Template)

It's recommended to read [this](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/ScriptData) if you are going to deal with scriptdata/XML files

## Available Modules
* [AddFilesModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/AddFilesModule)
* [ClassesModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ClassesModule)
* [ContactModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ContactModule)
* [HooksModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/HooksModule)
* [ModAssetModule (Mod Updating)](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModAssetModule)
* [LocalizationModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/LocalizationModule)
* [MenuModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/MenuModule)
* [PackageModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/PackageModule)
* [ScriptReplacementsModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ScriptReplacementsModule)
* [CrimeSpreeMissionModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/CrimeSpreeMissionModule)
* [KeybindModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/KeybindModule)
* [SoundsModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/SoundsModule)
* [WeaponSkinModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/WeaponSkinModule)
* [GlobalValueModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/GlobalValueModule)
* [HeistMusicModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/HeistMusicModule)
* [MenuMusicModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/HeistMusicModule)
* [InteractionsModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/InteractionsModule)
* [XMLModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/XMLModule)
* [AchievementsModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/AchievementsModule)
* [MaskMaterialModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MaskMaterialModule)
* [MaskModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MaskModule)
* [MaskPatternModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MaskPatternModule)
* [ModulesModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/ModulesModule)
* [TweakModifyModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/TweakModifyModule)
* [MeleeModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MeleeModule)
* [OptionModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/OptionModule)

WIP Pages:

* [WeaponModModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/WeaponModModule)
* [WeaponModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/WeaponModule)

Planned:
* PrePlanningModule

## Templates
This repo holds a few useful templates: https://github.com/ModWorkshop/BeardLib-Templates

BLT Mod Template [here](https://minhaskamal.github.io/DownGit/#/home?url=https://github.com/ModWorkshop/BeardLib-Templates/tree/master/BLT-Template)