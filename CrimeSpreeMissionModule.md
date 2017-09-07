# Module Definition

The module is inherited from [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase). So base parameters can be found there.

This module is used to add your level to the crime spree pool
## Module name

The name of the module you use as the meta of the module definition is 'CrimeSpreeMission' or 'CrimeSpreeMissionModule' if `_force_search` is set to true in the module definition.

## XML Structure

```xml
<CrimeSpreeMission id icon level type add>
</CrimeSpreeMission>
```
* `id` Id for the crimespree mission
* `icon` A preview texture for the level
* `level` The id of the level that is going to be in this crimespree mission
* `type` The type of the level, short, medium or long(if I'm not wrong short is stealth).
* `icon_rect` A table for the rectangle shape of the image(x,y,w,h), this can be used if your picture is inside a sprite texture, usage example:
```xml
<CrimeSpreeMission id="crimespree_custom" icon="guis/path/to/loaded/texture" level="some_custom_level" type="medium">
	<icon_rect>
		<value_node value="250"/>
		<value_node value="0"/>
		<value_node value="250"/>
		<value_node value="250"/>
	</icon_rect>
</CrimeSpreeMission>
```
* `add`

## Example
This example is what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)


```xml
<CrimeSpreeMission id="crimespree_custom" icon="guis/path/to/loaded/texture" level="some_custom_level" type="medium">
```
# Functions

## CrimeSpreeMissionModule:AddMissionDataToTweak(crimespree_tweak_data, tweak_data)
The function that injects the crimespree mission to the crimespree tweak data.