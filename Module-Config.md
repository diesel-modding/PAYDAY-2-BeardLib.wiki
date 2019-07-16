# XML Structure

```xml
<table name global_key>
    <ModuleName name _force_search ... />
</table>
```

#### `<table name global_key>`
See [ModCore](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModCore) for the parameters in the root table of the xml.

#### `<ModuleName name _force_search ... />`
Most modules will use [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase) as a base, so see this page for the common base parameters for modules.

* `ModuleName` The registered key of the module or the name of the class
* `_force_search` Bool that determines if the global table should be searched to find the class with the name `ModuleName` if that name was not registered with BeardLib.


If you would like to see a full example see: [mod template](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/tree/master/mods/BeardLib/Examples/Mod%20template)

## Available Modules
* [OptionModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/OptionModule)
* [AddFilesModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/AddFilesModule)
* [ClassesModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ClassesModule)
* [ContactModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ContactModule)
* [HooksModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/HooksModule)
* [ModAssetModule (Mod Updating)](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModAssetModule)
* [NarrativeModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/NarrativeModule)
* [LevelModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/LevelModule)
* [LocalizationModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/LocalizationModule)
* [MenuModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/MenuModule)
* [PackageModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/PackageModule)
* [ScriptReplacementsModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ScriptReplacementsModule)
* [CrimeSpreeMissionModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/CrimeSpreeMissionModule)
* [KeybindModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/KeybindModule)
* [SoundsModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/SoundsModule)
* [WeaponSkinModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/WeaponSkinModule)

WIP Pages:
* [AchievementsModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/AchievementsModule)
* [GlobalValueModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/GlobalValueModule)
* [HeistMusicModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/HeistMusicModule)
* [MenuMusicModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/HeistMusicModule)
* [InteractionsModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/InteractionsModule)
* [InstanceModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/InstanceModule)
* [MaskMaterialModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MaskMaterialModule)
* [MaskModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MaskModule)
* [MaskPatternModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MaskPatternModule)
* [MeleeModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MeleeModule)
* [ModulesModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/ModulesModule)
* [MusicModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MusicModule)
* [TweakModifyModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/TweakModifyModule)
* [WeaponModModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/WeaponModModule)
* [WeaponModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/WeaponModule)
* [XMLModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/XMLModule)
* [PrePlanningModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/PrePlanningModule)