All items including menus inherit the **Item** class, this means that all values and functions that this class has they have too.

# Item / Button / Divider
### Creation
Can be created inside menu type items:
```lua
MyRandomMenu:Button({
    name = "MyButton",
    text = "Press me!",
    on_callback = function(item)
        log("I was pressed!")
    end
})
```
Or if a Divider:
```lua
MyRandomMenu:Divider({
    name = "Divider",
    text = "I cannot be pressed :("
})
```
You can also create a quick divider like this
```lua
MyRandomMenu:Text("another_div")
```

### Basic values
* `name` [String] The name of the item, used to identify the item.
* `text` [String] The text or string_id(if localized) of the item's title.
* `help` [String] If defined, this will show help text in a tooltip near the item.
* `on_callback` [Function] The function that should be called if the item got its value changed or pressed(buttons only) The function gets called with the "item" parameter which you can use to get the value from.
* `enabled` [Boolean] Is the item enabled. If disabled, the item is grayed out.
* `visible` [Boolean] Should the item be rendered?
* `label` [Anything] Sets a "label" to the item, can be used if you need to mark a few items, delete items with label x or get items with label x.
* `position` [Function/String/Table]  Sets a custom position for the item, this overrides align items.
  * Function: function(item) item:Panel():set_position(0, 10) end
  * String: Left, Right, Top, Bottom, Center(can be combined)
  * Table: {0, 10}
* `index` [Number] Lets you insert the item in a specific place, setting this to 1 will put it as first item.
* `on_right_click` [Function] A function that should be called when pressing right click on an item(will not work if you have a context menu and did not change its key from right click)
* `inherit_value` [Table] A table where you can define values to **only** inherit to the items, this means that if you put a value inside of it and have a different value outside of it the outer one will not be inherited. Values that can inherit from other values like `help_localized` can from `localized` will not inherit as you'd expect them to.
* `private` [Table] A table that sets private values, any value inside of it will **not** inherit to the children at all.
* `highlight` [Boolean] Should the item be highlighted as soon as it's created?

### Context menu
* `items` [Table] Tells the item you need a context menu, the items can be defined like this: 
   * {{text = "Item" on_callback = ClassClbk(self, "clbk")}, "An item without callback"} *Currently you can't use a context menu on a ComboBox*.
* `open_list_key` [String/Idstring] Changes the key that opens the list(only mouse keys, left = "0" right = "1"(default))
* `searchbox` [Boolean] Adds a searchbox to the context menu.

### Inherit values
*Values that if are defined from a menu, are inherited by their items.*
* `localized` [Boolean] Is the item localized? defaults to false.
* `items_localized` [Boolean] Are context menu or combobox items localized? Defaults to `localized` value.
* `help_localized` [Boolean] Is the help text localized? Defaults to `localized` value.
* `size` [Number] The size of the item, defaults to 18.
* `offset`[Number/Table] How much is the item pushed in its x and y position(will shrink the item horizontally).
Typing a number will use that number for x,y offset.
* `text_offset`[Number/Table] Like offset but inside the item itself(will grow the item vertically).
* `font` [String] Font of the item. Defaults to "fonts/font_large_mf"
* `font_size` [Number] The size of the font(currently it might not be recommended to use it, use "size" instead).
* `kerning` [Number] The kerning of the text, like spacing between characters.
* `text_align`[String left/center/right] The horizontal placement of the text inside its own body, defaults to left.
* `text_vertical` [String top/center/bottom] Same as text_vertical but vertically, defaults to top.
* `size_by_text` [Boolean] Sets the item's size based of its text(used mostly by buttons and dividers)
* *`ignore_align` [Boolean] Should align items ignore the item when aligning?
* `bg_callbacks` [Boolean] Background callbacks call through menu ui's update function instead of calling the callback right away. This is done sometimes to avoid erroring in some place or not having to wait for callbacks to finish in the main thread. Usually this should be turned off.
### Customization
*Who doesn't like that ;)*

\* - *Does not inherit*

* `foreground` [Color] The foreground color, this includes text, anything beyond the background.
* `foreground_highlight` [Color] The foreground but when highlighted.
* `auto_foreground` [Boolean] MenuUI will try to guess which foreground color(white or black) will fit to the background color.
* `background_color` [Color] Color of the background for the item.
* `full_bg_color` [Color] Background that menu type items use in order to differentiate from background_color. You should use this value for menu type items.
* `unhighlight_color` [Color] Color of the item when un-highlighted (uses background_color otherwise).
* `highlight_color` [Color] The color of the background for the item but when highlighted.
* `accent_color` [Color] Accent color of the item, is set automatically for things like border color, scroll color and more.
* `line_color` [Color] Some items like the textbox and combobox have a line below their control, this controls their color, defaults to accent_color.
* `enabled_alpha`[Number 0-1] The opacity of the item while enabled, defaults to 1.
* `disabled_alpha` [Number 0-1] The opacity of the item when disabled, defaults to 0.5.
* `control_slice` [Number 0-1] The "slice" of the control, for example, the slider's slide, defaults to 0.5(50%).
* `w`[Number] A constant width for the item.
* *`max_width`[Number] This sets a maximum value for the width.
* *`min_width`[Number] This sets a minimum value for the width.
* *`max_height`[Number] This sets a maximum value for the height.
*`min_height`[Number] This sets a minimum value for the height.
* *`last_y_offset` [Number] Normally when the align items function reaches the end, it takes the last item's offset(or the one with largest bottom position) and adds it to the menu's height, this overrides it.
* `background_alpha` [Number] Opacity for the background.
* `context_background_color` [Color] Color of the context menu if present. Defaults to background_color (if set) or black color.
* `scroll_color` [Color] Color of any scroll (menu's scroll, context menu scroll etc)
* `click_btn` [Idstring] Sets the mouse button that runs the callback of the item.
* `delay_align_items` [Boolean] Delay align items is for any item that is a menu to essentially delay the align of items (which meant to reduce the amount of aligns are called) this is a good optimization method for complicated menus that you want MenuUI to automatically align.

### Animations
*Hopefully expanded in the future*
* `animate_colors` Should colors in the item be animated(on highlighting/un-highlighting)

### Border
* `border_color` Color for the border if used.
* `border_visible` [Boolean] Sets the whole border visible.
* `border_left` [Boolean] Sets the left border visible.
* `border_right` [Boolean] Sets the right border visible.
* `border_top` [Boolean] Sets the top border visible.
* `border_bottom` [Boolean] Sets the bottom border visible.
* `border_lock_height` [Boolean] Locks the height of the border to the title's height instead of the whole item.
* `border_center_as_title` [Boolean] Positions the border around the title.
* `border_position_below_title` [Boolean] Sets the bottom border below the title.
*Will probably change in the future to make it less confusing.*
* `border_size` [Number] The size of the border, probably can be used to set a size for the all border sides.
* `border_width` [Number] Width of the border.
* `border_height` [Number] Height of the border.
* `override_panel` [MenuUI Item] Can be used to override the panel of the item. For example, if you want to put the item inside a button.

### Functions
* `Name()` Returns the name of the item.
* `Text()` Returns the text of the item.
* `Label()` Returns the label of the item if is set.
* `SetEnabled(boolean enabled)` Sets whether the item is enabled or not.
* `SetVisible(boolean visible, boolean no_align)` Sets whether the item is visible or not. Normally if you set something visible or not the menu has to update itself so it can re-align items properly `no_align` can disable that if is set to true(mostly used for optimization)
* `SetCallback(function callback)` Sets a callback for the item.
* `SetLabel(anything label)` Sets a label for the item.
* `Configure(params)` Sets new parameters for the item and recreats the item.
* `Enabled()` Returns if the item is enabled.
* `Visible()` Returns if the item is visible.
* `Destroy()` Destroys the item(Don't worry it's safe to call).
* `Index()` Returns the place of the item. You should use this instead of item.index as this will find the exact place of it.
* `SetIndex(number index, boolean no_align)` Sets an index for the item, no_align will disable auto aligning if is set to true(important for the item's position to update).
* `SetLayer(number layer)` Sets a layer for the item. In other words, the higher the layer the higher it will be among other panels.
* `SetEnabledAlpha(alpha)` Sets enabled alpha.
* `SetDisabledAlpha(alpha)` Sets disabled alpha.
* `RunCallback(function clbk, params...)` Runs clbk or `on_callback` if is set, the callback will be called with the item as first parameter and then `params...` which can be anything.
* `Panel()` Returns the GUI panel of the item.
* `Parent()` Returns the parent menu of the item.
* `ParentPanel()` Returns the parent GUI panel of the item's panel.
* `TextHeight()` Returns the height of the title if is alive or 0 if not.
* `Inside(number x, number y)` Returns whether `x` and `y` is inside the item.
* `MouseFocused(number x, number y)` A better version of `Inside` that checks if the item is alive and visible and will use the mouse position if x and y are not defined.
* `alive()` Returns if the item's GUI panel is alive. Lets you do stuff like this: alive(item).
* `title_alive()` Returns whether the item has an alive title GUI text, mostly used internally.

#### Position and Size Functions
* `SetPosition(number x, number y)` Sets an exact position using X and Y.
* `SetPosition(table position)` Sets an exact position using X and Y inside a table(like {0, 10}).
* `SetPosition(function position)` Sets a position function, might look like this: function(item) item:Panel():set_x(0) end.
* `SetPosition(string position)` Sets a string position for the item, like: Left, Right, Top, Bottom, Center(can be combined).
* `X` Returns the X position.
* `Y` Returns the Y position.
* `W()/Width()` Returns the width.
* `H()/Height()` Returns the height.
* `Right` Returns the right position.
* `AdoptedItems()` Returns items taht were "adopted" by the item(aka injected).
* `Position()` Returns the last set position(not exact position).
* `Location()/LeftTop()` Returns the exact position of the item(X,Y).
* `RightTop()` Returns right and top(Y) position.
* `LeftBottom()` Returns left(X) and bottom position.
* `RightBottom()` Returns right and bottom position.
* `Center()` Returns the center X,Y position.
* `CenterX()` Returns the center X position.
* `CenterY()` Returns the center Y position.
* `OuterWidth()` Returns the X position added with X offset.
* `OuterHeight()` Returns the Y position added with Y offset.
* `Offset()` Returns the offset.
* `OffsetX()` Returns the X offset.
* `OffsetY()` Returns the Y offset.
* `TextOffset()` Returns the text offset.
* `TextOffsetX()` Returns the X text offset.
* `TextOffsetY()` Returns the Y text offset.