**It's recommended to first read about the base item before reading about other items https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MenuUI-Item**

# ImageButton/Image

### Creation
Can be created inside menu type items:
```lua
    MyRandomMenu:ImageButton({
        name = "MyImageButton",
        texture = "path/to/my/texture",
        on_callback = function(item)
            log("I was pressed!")
        end
    })
```
Or if you need a divider type image:
```lua
    MyRandomMenu:Image({
        name = "MyImageButton",
        texture = "path/to/my/texture"
    })
```

### Values
* `texture` Texture of the image.
* `texture_rect` Texture rectangle of the image, if used. Pivot points have to be left and top of what you need.
* `icon_w` Specific width for the image(unlike 'w' which gets subtracted with the x image offset)
* `icon_h` Specific height for the image(unlike 'h' which gets subtracted with the y image offset)
* `img_offset` [Table/Number] Offset for the image, useful if you want to have the image smaller while button itself bigger, defaults to {0,0}
* `img_offset_x` [Number] Specific x offset for the image.
* `img_offset_y` [Number] Specific y offset for the image.
* `highlight_image` [Boolean] Should the image change color when highlighting(uses forground color)

### Functions
* `SetImage(texture, texture_rect)` Sets a texture and texture rectangle for the item.