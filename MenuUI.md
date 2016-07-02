MenuUI is a new UI class that will allow you to build much more customizable menus currently its still WIP.
***
* Building a new menu: 
```Lua
local menu = MenuUI:new({
    background_alpha = 0.4,
    background_color = Color(0.2, 0.2, 0.2),
    text_color = Color.white,
    marker_color = Color("33476a"):with_alpha(0),
    marker_highlight_color = Color("33476a"),
    mouse_clbk_override = true,
    mouse_pressed = callback(self, self, "mouse_pressed"),
    mouse_released = callback(self, self, "mouse_released"),
    mouse_moved = callback(self, self, "mouse_moved"),
    create_items = callback(self, self, "create_items"),
}) 
```
***
* Menu look:

Some of the values such as : text_color, marker_color, marker_highlight_color can be overridden by the items.
and values such as : background_color and background_alpha can overridden by the new menus.
background_color : The background color
background_alpha : The background alpha(transparency value) 
text_color : The color of items created in this menu.
marker_color : The color of the items marker.
marker_color_highlight : The color of the items marker when highlighted.
***
* Callbacks:

You can add callbacks to mouse_pressed, mouse_released, mouse_moved, key_pressed and key_released after MenuUI is done with those functions.
mouse_clbk_override : enabled by default.
***
* Creating the items: 

The inside menus can be created after you make a new menu or by making create_items callback

create_items = callback(self, self, "create_items")
the callback function will look like this:
```Lua
function SomeClass:create_items(menu)
 
end
```
