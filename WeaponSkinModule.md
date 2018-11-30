# Module Definition

The module is inherited from [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase). So base parameters can be found there.

## Module Name

The name of the module you use as the meta of the module definition is 'WeaponSkin' or 'WeaponSkinModule' if `_force_search` is set to true in the module definition.

## XML Structure

```xml
<WeaponSkin id weapon_id name desc rarity skin_folder locked unique_name>
    <skin_attachments>
        <value_node value= weapon_mod_id />
    </skin_attachments>
</WeaponSkin>
```

* `id` The id of your skin, which will be added in the tweak data table. It must be unique and not used by another skin.
* `weapon_id` The weapon id that the skin will be attached to. For a full list check here: https://modworkshop.net/wiki.php?action=view&id=7
* `name` The string id that the skin will use as a name.
* `desc` (Optional) If used, it will show a description below the skin name in the inventory.
* `rarity` The skin rarity. Can be one of the following : `common`, `uncommon`, `rare`, `epic`, `legendary`
* `locked` (Optional) If set to true, it will act like the old legendary skins and won't allow the weapon modification if the skin is applied.
* `unique_name` (Optional) If set to true, it will make the current weapon name the same as the skin name in the player's inventory. They cannot modify it afterwards.

### Skin Attachments
Another optional option, you can setup attachments for your skin, working the same as most of rare/epic/legendary skins in the game.

* `weapon_mod_id` The weapon mod id that will be automatically added when the player use your skin.

**Note** You must include the 'base' parts as well, otherwise, the weapon will have no body or barrel.
For a list of attachments, check the tweak data tables or here: https://modworkshop.net/wiki.php?action=view&id=2 and https://modworkshop.net/wiki.php?action=view&id=3

## Examples
These examples are what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)

```xml
<WeaponSkin id="colt_infinite_red" weapon_id="new_raging_bull" name="bm_wskn_infinite_red" rarity="uncommon" skin_folder="InfiniteRed" />
```

```xml
<WeaponSkin id="colt_infinite_red" weapon_id="new_raging_bull" name="bm_wskn_infinite_red" rarity="uncommon" skin_folder="InfiniteRed">
    <skin_attachments>
        <value_node value="wpn_fps_pis_rage_g_ergo" />
        <value_node value="wpn_fps_pis_rage_b_long" />
        <value_node value="wpn_fps_pis_rage_body_smooth" />
    </skin_attachments>
</WeaponSkin>
```

This will add a uncommon skin named "bm_wskn_infinite_red" to the weapon "new_raging_bull".