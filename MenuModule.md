# Module Definition

The module is inherited from [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase). So base parameters can be found there.

## Module name

The name of the module you use as the meta of the module definition is 'Menu' or 'MenuModule' if `_force_search` is set to true in the module definition.

## XML Structure

```xml
<Menu>
    <menu parent_node name node_name title_id desc_id>
        <merge_data ...>
            ...
        </merge_data>
        <sub_menu key ...>
            ...
        </sub_menu>
        <item_group key/>
        <divider name size>
            <merge_data ...>
                ...
            </merge_data>
        </divider>
    </menu>
</Menu>
```

#### `<menu parent_node name node_name title_id desc_id>`
* `parent_node` string key/name of the node which the menu should be parented to
* `name` The foundation of the base name of the node. Defaults to the name of the mod plus the defined name of the module (name parameter or "Menu")
* `node_name` The name of the node, defaults to the resulting `name` plus 'Node'
* `title_id` Localization id of the title of the node's button, defaults to the resulting `name` plus 'ButtonTitleID'
* `desc_id` Localization id of the desc of the node's button, defaults to the resulting `name` plus 'ButtonDescID'

#### `<sub_menu key ...> ...`
* `key` The key/name of the module you may or may not be referencing for the creation of the items for this menu. [OPTIONAL]. If this is specified, the 'BuildMenu' function will be called on the module with the key, to create the items for this menu.
* `...` This can be any of the parameters you see in the main `menu` node. Only has an affect if `key` is not specified.

#### `<item_group key/>`
* `key` The key/name of the module you are referencing for creating the items inside the current node. [REQ], with this the 'InitializeNode' function will be called on the module to create the items from the Module inside of the current node

#### `<divider name size>`
* `name` The name of the divider
* `size` The height of the divider

#### `<merge_data ...> ...`
* `...` Any additional parameters you wish to be included in the table

## Example

This example is what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)

```xml
<Menu>
    <menu>
        <sub_menu key="Options"/>
        <divider name="UpdateDivider" size="20"/>
        <item_group key="AssetUpdates"/>
    </menu>
</Menu>
```

This will produce an options menu in the Mod Options node, with the Options sub_menu, a divider and the items from the menu for the AssetUpdates.

# Functions

## MenuModule:create_hooks()

This is called normally by the module's init function, this is what will register the hooks for the creation of the menus.
