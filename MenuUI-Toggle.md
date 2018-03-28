**It's recommended to first read about the base item before reading about other items https://github.com/simon-wh/PAYDAY-2-BeardLib/wiki/MenuUI-Item**

# Toggle
### Creation
Can be created inside menu type items:
```lua
    MyRandomMenu:Toggle({
        name = "MyToggle",
        text = "This is a toggle",
        value = true,
        on_callback = function(item)
            log("I was toggled to", tostring(item:Value()))
        end
    })
```

## Values
* `value` [Boolean] Value of the toggle true for on false for off.
### Functions
* `Value()` Returns the boolean value of the toggle.
* `SetValue(boolean value, boolean run_callback)` Sets the value of the item. `value` is the boolean value and `run_callback` decides whether to run the callback after the value is set.