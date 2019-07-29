Updated for version 3.38.

This page is missing some information.

# Module Definition

The module is inherited from [ItemModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase#ItemModuleBase). So base parameters can be found there.

This modules let's you add melee weapons.

## Module name

The name of the module you use as the meta of the module definition is 'WeaponMod' or 'WeaponModModule' if `_force_search` is set to true in the module definition.

## XML Structure
```xml
<WeaponMod id based_on type .../>
```

### `<WeaponMod ...>`
|Parameter|Type|Description|
|--|--|--|
|id|String|The ID of the part|
|based_on|String|An ID of an existing weapon part you want to base your part on. Full list here https://modworkshop.net/wiki.php?action=view&id=3
|type|String|The type of the part. Can be:  `ammo`, `barrel`, `barrel_ext`, `barrel_lock`, `bayonet`, `bipod`, `body`, `bolt`, `bonus`, `custom`, `cylinder`, `drag_handle`, `ejector`, `ejector_l`, `ejector_r`, `ejectorpin`, `extra`, `firepin`, `foregrip`, `foregrip_ext`, `gadget`, `grip`, `hammer`, `left_hammer`, `left_slug`, `lock_arm`, `lower_body`, `lower_receiver`, `lower_reciever`, `magazine`, `meter_l`, `meter_r`, `rail`, `right_hammer`, `right_slug`, `safety`, `sight`, `sight_special`, `slide`, `stock`, `stock_adapter`, `switch`, `swiwel_1`, `swiwel_2`, `underbarrel`, `upper_body`, `upper_receiver`, `upper_reciever`, `vertical_grip`
|sub_type|String|The sub type of the part. Like a silencer is a barrel extension (barrel_ext) and a supressor. The types: `ammo`, `ammo_custom`, `ammo_dragons_breath`, `ammo_explosive`, `ammo_piercing`, `ammo_poison`, `ammo_slug`, `autofire`, `bipod`, `bonus_stats`, `bonus_team`, `flashlight`, `grenade_launcher`, `laser`, `second_sight`, `silencer`, `singlefire`
|global_value|String|[Broken at the moment] For packs of mods, a global id assigned to all. A nice way to label your mods. You'll still have to create the global value through [GlobalValueModule](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/GlobalValueModule) 
|weapons|Table|A table of weapon ids (factory ids) that the weapon part can be added to|
|weapons_override|Table|A table of weapons and the override they should have for the part|
|parts_override|Table|A table of weapon mods and the override they should have for the part|
|parts_forbids|Table|A table of weapon mods ids that can't work with the part|
|unit|String|Optional path to the first person unit. Defaults to units/mods/weapons/wpn_fps_`id`/wpn_fps_`id` You still need to add it through [AddFiles](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/AddFiles) and all its dependencies such as object and material config|
|third_unit|String|Optional path to the third person unit. You usually don't need a third person unit for weapon parts|
|stance_mod|Table|A table of weapon ids -> translation and rotation. Usually used by sights to set a custom stance for the weapon mod (Lets you align the weapon with the sight to the center of the screen)|
|name_id|String|Localization ID for the title (Defaults to bm_wp_ + `id`)
|texture_bundle_folder|String|Optional folder to contain the icon. The path will be guis/dlcs/`texture_bundle_folder`/textures/pd2/mods/icons/masks/`id`.
|is_a_unlockable|Boolean|Makes the item unlockable. Defaults to true|
|droppable|Boolean|Makes the item droppable through the end screen cards|
|stats|Table|Table of stats that the part adds to the weapon|
|perks|String/Table|A string or a table of perks that the part adds|
|a_obj|String|

And any other tweakdata value. There are more that are not listed here yet.

### The icon
The icon will be stored in guis/textures/pd2/blackmarket/icons/mods (unless you use texture_bundle_folder) and will be named `id`.texture then add it using [AddFiles](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/AddFiles).

## Example

This example is what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)

```xml
<WeaponMod based_on="wpn_fps_saw_m_blade_sharp" id="saw_sawblade" type="magazine">
    <weapons>
        <value_node value="wpn_fps_saw"/>
        <value_node value="wpn_fps_saw_secondary"/>
    </weapons>
</WeaponMod>
```

This will add another saw blade to the saw. Based on an existing saw blade. You will still need to localize the title of the part. In this case `wpn_fps_saw_sawblade` will need to be localized using [LocalizationModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/LocalizationModule). And add unit, object, material_config, textures and icon through [AddFiles](https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/AddFiles)

### Template
Download template here: https://github.com/Luffyyy/BeardLib-Templates/Weapon%20Mod%20template