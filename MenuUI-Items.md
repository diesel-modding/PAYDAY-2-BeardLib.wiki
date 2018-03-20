**This page is missing some information and will be updated**

All items including menus inherit the **Item** class, this means that all values and functions that this class has they have too.

## Item
### Basic values
* `name` [String] The name of the item, used to identify the item.
* `text` [String] The text or string_id(if localized) of the item's title. 
* `on_callback` [Function] The function that should be called if the item got its value changed or pressed(buttons only) The function gets called with the "item" parameter which you can use to get the value from.
* `enabled` [Boolean] Is the item enabled. If disabled, the item is grayed out.
* `visible` [Boolean] Should the item be rendered?
* `label` [Anything] Sets a "label" to the item, can be used if you need to mark a few item, delete items with label x or get items with label x.
* `position` [Function/String/Table]  Sets a custom position for the item, this overrides align items.
  * Function: function(item) item:Panel():set_position(0, 10) end
  * String: Left, Right, Top, Bottom, Center(can be combined)
  * Table: {0, 10}
### Inherit values
*Values that if are defined from a menu, are inherited by their items.*
To make the values private, put them inside a table named "private" when instantiating the item*
* `size` [Number] The size of the item, defaults to 18.
* `offset`[Number/Table] How much is the item pushed in its x and y position(will shrink the item horizontally).
Typing a number will use that number for x,y offset.
* `text_offset`[Number/Table] Like offset but inside the item itself(will grow the item vertically).
* `localized` [Boolean] Is the item localized?
* `font` [String] Font of the item. Defaults to "fonts/font_large_mf"
* `font_size` [Number] The size of the font(currently it might not be recommended to use it, use "size" instead.
* `kerning` [Number] The kerning of the text, like spacing between characters.
* `text_align`[String left/center/right] The horizontal placement of the text inside its own body, defaults to left.
* `text_vertical` [String top/center/bottom] Same as text_vertical but vertically, defaults to top.
* `size_by_text` [Boolean] Sets the item's size based of its text(used mostly by buttons and dividers)
* `ignore_align` [Boolean] Should align items ignore the item when aligning?
### Customization
*Who doesn't like that ;)*
\* - *Does not inherit*
* `foreground` The foreground color, this includes text, anything beyond the background.
* `foreground_highlight` The foreground but when highlighted.
* `auto_foreground` MenuUI will try to guess which foreground color(white or black) will fit to the background color.
* `background_color` Color of the background for the item.
* `highlight_color` The color of the background for the item but when highlighted.
* `accent_color` Accent color of the item, is set automatically for things like border color, scroll color and more.
* `enabled_alpha`[Number 0-1] The opacity of the item while enabled, defaults to 1.
* `disabled_alpha` [Number 0-1] The opacity of the item when disabled, defaults to 0.5.
* `control_slice` [Number 0-1] The "slice" of the control, for example, the slider's slide, defaults to 0.5(50%).
* `w`[Number] A constant width for the item.
* *`max_width`[Number] This sets a maximum value for the width.
* *`min_width`[Number] This sets a minimum value for the width.
* *`max_height`[Number] This sets a maximum value for the height.
*`min_height`[Number] This sets a minimum value for the height.
* `last_y_offset` [Number] Normally when the align items function reaches the end, it takes the last item's offset(or the one with largest bottom position) and adds it to the menu's height, this overrides it.
* `background_alpha` [Number] Opacity for the background.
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