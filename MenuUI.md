
**This page is missing some information and will be updated**

MenuUI is a built-in menu system in BeardLib that allows you to make menus that are simpler, faster and better looking than the current menu system pd2 has to offer.

# Why was it created?

When I started working on the editor I was in a dilemma on whether to use the in game menu system or make my own thing. and well, the normal menu system(aka MenuNodeGUI) is really limited and old, and it's far too complex for what it's trying to achieve plus not talking about how unfriendly it is when you want to do something more complex.

# What does it offer
* Simple yet extensive menu system
* Textboxes that support copy pasting and have a history table for undo and redo and in general much more responsive than any input box overkill made.
* Combo Boxes instead of multi choice
* 4 ways to position items, normal(rows), grid(fit items), position string(left, right, center, bottom, top, etc) and position function(function is called when the items need to get re-positioned)
* More

## MenuUI Object
The root of your menu, this will take care of events to supply to the items such as mouse movement and keyboard input and to toggle your menu.

You can create the menu anytime. However, if you're creating it before managers.gui_data gets initialized you'll have to use the "create_items" value callback so MenuUI can create the items when it's ready.

```lua
self._menu = MenuUI:new({
    name = "YourMenuName",
    create_items = callback(self, self, "CreateItems"),
})
```
Values:
each value in MenuUI classes gets automatically merged into the class, you can add your own values and even can replace core functions if you want!
some values however, get some special treatment, like the offset value and some get replaced automatically like the height and width value.

General 
* `name` [String] The name of your MenuUI, can be used to identify it.
* `create_item` [Function] The function will always get called when MenuUI finishes building, you don't have to use it if you're building your menu after managers.gui_data gets created but it's recommended to use it either way.
* `layer` [Number] The layer is simply the drawing priority for the engine's GUI, if your menu is hidden by the default menus or any other menus you can increase this.

Colors/Customization
* `background_color` [Color] Color of the background for the MenuUI object. 
* `background_blur` [Boolean] **Replaces background_color** Should the background of the menu be blurred?
* `help_background_color` [Color] Background color of the help popup.
* `help_color` [Color] Color of the help popup text.
* `help_font` [String] Font of the help popup text.
* `help_font_size` [Number] Font size of the help popup text.
* `animate_toggle` [Boolean] Should MenuUI show/hide with an animation.
Logic
* `show_help_time` [Number] How much seconds after the user highlights the item should the help popup show

Functions:
* `Enabled`[Returns a Boolean] whether the menu is enabled or not.
* `Enable` Enables the menu.
* `Disable` Disables the menu.
* `Toggle` Toggles the menu, if its enabled then it will disable the menu if not it will enable it.
* `MouseInside` [Returns a Boolean] If any menu has the mouse inside, useful if your menu has more functions to it.
* `ShouldClose` [Returns a Boolean] Should the menu close, returns false if the menu is focused on something.
* `GetMenu(name, shallow)` [Returns Menu/Group]
   * `name` Name of the menu.
   * `shallow` Search in the children of the menu?
 * `GetItem(name, shallow)` [Returns any item including menus]
   * `name` Name of the item.
   * `shallow` Search inside the children of the menu?
* `Focused` [Returns a Boolean] Returns true if any menu has a highlighted item or user is currently typing in an inputbox.
* `Typing` [Returns a Boolean] Returns true if the user is typing in an inputbox.

Item functions:
Each item function has parameters value which is a table that you feed the values into.

* `Menu` a simple menu.
* `Group` like menu but can have a title and is toggleable, currently its background is not a full background like the one in the Menu item.
* `DivGroup` like a group but has no toggle.

All items page: https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MenuUI-Items
