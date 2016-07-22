# Module Definition

The module is inherited from [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase). So base parameters can be found there.

## Module name

The name of the module you use as the meta of the module definition is 'contact' or 'ContactModule' if `_force_search` is set to true in the module definition.

## XML Structure

```xml
<contact id name_id desc_id package assets_gui>
    <merge_data ... >
        ...
    </merge_data>
</contact>
```

#### `<contact id name_id desc_id package assets_gui>`

* `id` string id of the contact [REQUIRED]. This is used as the key for when it is added to the tweak_data
* `name_id` The localization id for the name of the contact, this is localized when the name of the contact is being displayed.
* `desc_id` The localization id for the description of the contact.
* `package` The package/bundle to be loaded which contains the assets used for the contact.
* `assets_gui` The path of the gui file which is to be used by the contact.

#### `<merge_data ... > ...`
* `...` Any data which is not in the main contact node definition, but you wish to be included in the tweak data definition

## Example

This example is what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)

```xml
<contact id="shatter" name_id="heist_contact_shatter" desc_id="heist_contact_shatter_description" package="packages/contact_interupt" assets_gui="guis/mission_briefing/preload_contact_interupt"/>
```

# Functions

## ContactModule:RegisterHook()

This registers the Hooks which will add the contact to the game. This will be automatically called if the module is being used under the MapFramework. Otherwise it must be manually called, best would be `lib/tweak_data/enveffecttweakdata` as it is the last tweak_data class to be defined before everything is instantiated.
