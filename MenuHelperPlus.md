MenuHelperPlus is effectively an extension on the 'MenuHelper' found in the base of BLT. So you will find that a lot of variable names will be the same (intentionally).

Side note: `merge_data` will be used a lot in this page, effectively it means a table that should be merged using 'table.merge'. So extra variables that you want included can be put into that table and they will be added to the main table.

# Functions

## MenuHelperPlus:NewMenu(params)

This function will create a new menu, not a node a menu. As in 'start_menu' or 'pause_menu' which contains nodes.
* `params` the table of parameters for the new menu

### `params` parameters

#### Required
* `name` the name of menu
* `id` the ID of the menu
* `fake_path` the string representation of the path that should be used to 'fake' the script_data function and then insert our own data into that call. (Shouldn't include an extension)
* `init_node` a table which includes data for the initial node present in the menu
* `init_node : name` the name of the initial node in the menu

#### Optional
* `callback_handler` this is the string representation of the class which should be used as the callback handler for the menu (Default is "MenuCallbackHandler")
* `input` this is the string representation of the class which should be used as the menu's 'input' (Default is "MenuInput")
* `renderer` this is the string representation of the class which should be used as the menu's 'renderer' (Default is "MenuRenderer")
* `merge_data` this is a table which contains any data that you wish to be merged with the data of the menu (Could include stuff such as new nodes, however for this `AddNode` should be used)
* `init_node : align_line` 
* `init_node : back_callback` the string representation of the function that should be called upon leaving the node. (Should be a function in the callback_handler used by the menu)
* `init_node : gui_class` this is the string representation of the class which should be used to form the gui of the node (Defaut is "MenuNodeMainGui")
* `init_node : menu_components`
* `init_node : modifier`
* `init_node : refresh`
* `init_node : topic_id`
* `init_node : legends`