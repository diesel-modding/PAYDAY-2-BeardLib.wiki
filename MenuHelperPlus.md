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
* `callback_handler` string representation of the class which should be used as the callback handler for the menu (Default is "MenuCallbackHandler")
* `input` string representation of the class which should be used as the menu's 'input' (Default is "MenuInput")
* `renderer` string representation of the class which should be used as the menu's 'renderer' (Default is "MenuRenderer")
* `merge_data` table which contains any data that you wish to be merged with the data of the menu (Could include stuff such as new nodes, however for this `AddNode` should be used)
* `init_node : align_line` 
* `init_node : back_callback` string representation of the function that should be called upon leaving the node. (Should be a function in the callback_handler used by the menu)
* `init_node : gui_class` string representation of the class which should be used to form the gui of the node (Defaut is "MenuNodeMainGui")
* `init_node : menu_components` string which contains a list of the components which should be shown in the menu, separated with a space 
* `init_node : modifier` string representation of the class(es) that should be used as the 'modifier' of the node (separated using a space)
* `init_node : refresh` string representation of the class(es) that should be used as the 'refresh' object of the node (separated using a space)
* `init_node : topic_id` string which is the ID of the topic of the node
* `init_node : legends` table of legends which should be added to the node
* `init_node : legends :: name` name of the legend
* `init_node : legends :: pc` bool that determines if it should be shown when using a keyboard (Default is false)
* `init_node : legends :: visible_callback` string representation of a function which would return a bool that determines if the legend is visible