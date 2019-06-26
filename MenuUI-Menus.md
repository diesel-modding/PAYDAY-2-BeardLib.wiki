All values and functions are inherited from here:
https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MenuUI-Item
# Holder
The most simple type of menu. Only holds items.


# Menu
A Menu is a menu type with a scroll-able panel for the items.
### Creation
Can be created through MenuUI and any menu type item like this:
```lua
MyRandomMenu:Menu({
    name = "2ndMenu"
})
```

## Values
* `scrollbar` Should there by a scrollbar for the menu? You should set this to false if you are sure the menu will never have too many items to require a scrollbar. Defaults to true if the menu has `auto_height` set to false or `min_height` not set to null or `max_height` not set to null.
* `scroll_width` Set a custom size for the scrollbar. Defaults to 8.


## Functions

* `SetScrollSpeed(number speed)` Sets the scrolling speed.
* `SetSize(number w, number h)` Sets the size for the menu. `w` is the width and `h` is the height `w` and `h` can be null and will default to the current size if not defined.
* `ScrollY()` [Number] Returns the current scroll Y position. Useful if you want to retain the position of the scroll.
* `SetScrollY(number y)` Sets the Y position of the scroll.


# Group/DivGroup
The group is a menu type that inherits `Menu`. It features a title and a scroll-able panel for items. 
Additionally allows you to close and open the menu.

## Creation
Can be created through MenuUI and any menu type item like this:
```lua
MyRandomMenu:Group({
    name = "2ndMenu",
    text = "A group!"
})
```
or if a DivGroup:
```lua
MyRandomMenu:DivGroup({
    name = "3rdMenu",
    text = "Div group!"
})
```
## DivGroup
The difference between Group and DivGroup is that div group sets `divider_type` to true which makes the item like a divider but it has items, this also disables toggling for the group.

### Values
* `closed` is the group closed?

### Functions
* `ToggleGroup()` Toggles the group, if it's closed then it will open it and if not it will close it.
* `CloseGroup()` Closes the group.
* `OpenGroup()` Opens the group.

# PopupMenu
A menu that is like a simple button. But, opens up a popup menu when pressed.
Kind of like those context menus in every Windows app.


# NoteBook
*Inherits `Menu`*
A menu that is like a notebook; it has pages. You can control the page using the arrow keys at the top right corner of the menu.