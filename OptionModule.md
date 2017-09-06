# Module Definition

The module is inherited from [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase). So base parameters can be found there.

## Module name

The name of the module you use as the meta of the module definition is 'Options' or 'OptionModule' if `_force_search` is set to true in the module definition.

## XML Structure

```xml
<Options save_file loaded_callback auto_build_menu auto_load>
    <options name node_name title_id desc_id build_items>
        <merge_data ...> ... </merge_data>
        <option name type value_changed converter enabled_callback default_value disabled title_id desc_id hidden>
            <merge_data ...> ... </merge_data>
        </option>
        <option type="multichoice" values_tbl save_value ...> ...
            <values> <value_node value/> ... </values>
        </option>
        <option type="number" min max step show_value ...> ... </option>
        <option type="bool" ...> ... </option>
        <option type="colour" alpha scale_factor step min max ...> ... </option>
        <option type="vector" scale_factor step min max ...> ... </option>
        <option_group build_menu ...> ... </option_group>
        <option_set not_pre_generated items_tbl populate_items ...>
            <items> </items>
            <item_parameters ...> ... </item_parameters>
        </option_set>
    </options>
</Options>
```

#### `<Options save_file loaded_callback auto_build_menu auto_load>`
* `save_file` String filename of the save file, relative to the SavePath. [DEFAULT: 'ModName_Options.txt']
* `loaded_callback` Function path/name of a function which should be called when the Options are loaded.
* `auto_build_menu` Bool that determines if the menu should be automatically built. [DEFAULT: True]
* `auto_load` Bool that determines if the options should be automatically loaded. [DEFAULT: True]

#### `<options name node_name title_id desc_id build_items>`
* `name` The base name of the options group. Only required if it is an option_set or option_group.
* `node_name` The name of the node that holds the options.
* `title_id` The localization id of the title of the button for this options node
* `desc_id` The localization id of the description of the button for this options node
* `build_items` Bool that determines if the items in the menu should be created

#### `<merge_data ...> ... </merge_data>`
* `...` Any additions parameters which should be included in the item/node definition

#### `<option name type value_changed converter enabled_callback default_value disabled title_id desc_id hidden>`
* `name` The name of the option. [REQUIRED]
* `type` The option type. Options are `multichoice`, `number`, `bool`, `colour` and `vector`
* `value_changed` Function path/name which is called once the value of the option has been changed. This is given the parameters 'name' and 'value' of the option.
* `converter` Function path/name which is called to convert the value of option once GetValue param #2 is given 'true'
* `enabled_callback` Function path/name which should return a bool that determines if the option is enabled.
* `default_value` the default value of the option
* `disabled` Bool that determines if the option is disabled
* `title_id` Localization id of the title of the option. [DEFAULT: ModNameOptionNameTitleID]
* `desc_id` Localization id of the description of the option. [DEFAULT: ModNameOptionNameDescID]
* `hidden` Bool that determines if the option is hidden in the menu

#### `<option type="multichoice" values_tbl save_value ...> ...`
* `values_tbl` Path/Name of a table that holds all the values for the multichoice option
* `save_value` Bool that determines if the value of the option should be saved or the index. This is useful if you have a variable amount of values which may have ones inserted in the middle or the end and the value should be retained.
* `...` All the rest of the parameters as sown in the main `option` documentation

#### `<values> <value_node value/> ... </values>`
This allows you to define the multichoice items in the xml.
* `...` Repeating 'value_node'
The `<value_node value/>` allows you to have a value which is part of the table. Where `value` is the value you are looking for.

#### `<option type="number" min max step show_value ...> ... </option>`
* `min` The minimum value of the option in the menu
* `max` The maximum value of the option in the menu
* `step` The step value of the option in the menu
* `show_value` Bool that determines if the value should be shown on the option in the menu
* `...` Additional parameters from the main option documentation

#### `<option type="colour" alpha scale_factor step min max ...> ... </option>`
* `alpha` Bool that determines if there should be an option for the alpha of the colour in the menu.
* `scale_factor` Number which is what the values of the colour are scaled up to. E.g. 255 so that it is more intuitive for the user.
* `step` The step of the options for the colour
* `min` The minimum value of the options for the colour
* `max` The maximum value of the options for the colour
* `...` Additional parameters as documented in the base option.

#### `<option type="vector" scale_factor step min max ...> ... </option>`
* `scale_factor` `step` `min` `max` Same as defined above with the colour option.

#### `<option type="table"/>`
The table option type is used to save tables into the options config, the menu will not create anything for this item, mostly this item is the same as the others just that default_value is a table like seen in here:
```xml
<option name="Something" type="table">
	<default_value/>
</option>
```

#### `<option_group build_menu ...> ... </option_group>`
The option_group is used for grouping of similar options, this will create a sub menu in the parent node for the options.
* `build_menu` Bool that determines if this sub menu should be built in the options menu
* `...` Same parameters as defined in the main `options` docs. The option_group can hold sub_menus in the form of option_groups or option_sets and sub options.

#### `<option_set not_pre_generated items_tbl populate_items ...>`
The option set is used to create a collection of options which have similar parameters. This is used in PD:TH Hud to create the options for Heist Specific colour grading, as it generates the set of options based on the values from the tweak_data.
* `not_pre_generated` Bool that determines if the options are pre_generated. This should be used if you are saving options which are not fixed and you just want to store values. This is used in  the BeardLib-Editor to save the prefabs for the map editor.
* `items_tbl` Path/Name of a table which contains data for the items which are part of the option_set. It should be setup like a table of sub tables which contains the item parameters for an option, these will overwrite any of the `item_parameters` that were defined.
* `populate_items` Path/name of a function which returns a table for the items. See: above detail.
* `...` Additional parameters, as detailed in the main 'options' docs

#### `<items> </items>`
This can be used to define the items for the option set. See: 'items_tbl' definition above.

#### `<item_parameters ...> ... </item_parameters>`
* `...` Item parameters as defined in the docs for the 'option' node.

## Example

See: [Mod Template](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/blob/master/mods/BeardLib/Examples/Mod%20template/config.xml)

# Functions
