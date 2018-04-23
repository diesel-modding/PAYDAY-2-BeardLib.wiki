It's recommended to first read about the base item before reading about menus
https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MenuUI-Item

### Menu

### Creation
Can be created through MenuUI and any menu type item like this:
```lua
MyRandomMenu:Menu({
    name = "2ndMenu"
})
```

### Values
* `scrollbar` Should there by a scrollbar for the menu? You should set this to false if you are sure the menu will never have too many items to require a scrollbar. Defaults to true if the menu has `auto_height` set to false or `min_height` not set to null or `max_height` not set to null.
* `scroll_width` Set a custom size for the scrollbar. Defaults to 8.
* `background_visible` Should background be visible? Defaults to true if the menu is not Group.
* `background_blur` Should the background be a blurred background? (`background_color` wil not work with this)
* `auto_height` Should the menu automatically set the height based on items it has? Defaults to true if menu is a group.
* `auto_align` Should the menu automatically align items when for example, an item gets added or removed, an item gets its visibilty toggled? If you have many items it would be more recommended to set this to false and use manual align by calling menu:AlignItems(true) when you do things such as adding/removing items.

### Functions

* `SetScrollSpeed(number speed)` Sets the scrolling speed.
* `RecreateItems()` Recreats all items.
* `SetSize(number w, number h)` Sets the size for the menu. `w` is the width and `h` is the height `w` and `h` can be null and will default to the current size if not defined.
* `SetVisible(boolean visible, boolean animate, boolean no_align)` Same as `Item:SetVisible(boolean visible, boolean no_align)` Only adds another parameter called `animate` to animate visibiity set.
* `AlignItems(boolean menus, boolean no_parent)` Aligns items using the set `align_method`, `menus` sets whether to align first the children menus before aligning for the menu, `no_parent` will disable aligning of parent menu after the menu is aligned(note that when `menus` is on it sets `no_parent` to true for the children so it won't cause a stack overflow).
* `GetMenu(string name, boolean shallow)` Searches for an item of type menu. `name` name of the menu, `shallow` limit search to the current menu? Or search the items of the items?
* `GetItem(string name, boolean shallow)` Searches for an item. `name` name of the item, `shallow` limits search to current menu.
* `ClearItems(anything label)` Clear all items. `label` if a label is defined, this will only remove items that have the label.
* `GetItemByLabel(anything label, boolean shallow)` Basically `GetItem` but uses a label instead of a name.
* `RecreateItem(Item item, boolean align_items)` Recreats an item. `item` the item that should be recreated, `align_items` should items be re-aligned after the recreation?
* `RemoveItem(Item item)` Removes an item. Mostly unused, you can use Item:Destroy() instead.
* `Items()` Returns the list of the items(Be careful it's not a cloned list and any changes to it can affect the items)
* `ItemsWidth()` Returns the width of the items panel, very useful when you're trying to fit items in the menu.
* `ItemsHeight()` Returns the height of the items panel.
* `ItemsPanel()` Returns the items panel.
* `Create(type, ...)` Creats any item based on what you write in `type`, the rest is what you're supposed to write when creating the item normally, useful when you want to make an item but want it a different type sometimes.

# Group/DivGroup

### Creation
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
### DivGroup
The difference between Group and DivGroup is that div group sets `divider_type` to true which makes the item like a divider but it has items, this also disables toggling for the group.

### Values
* `closed` is the group closed?

### Functions
* `ToggleGroup()` Toggles the group, if it's closed then it will open it and if not it will close it.
* `CloseGroup()` Closes the group.
* `OpenGroup()` Opens the group.