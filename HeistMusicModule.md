Updated for version 3.38.

# Module Definition

The module is inherited from [ItemModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase#ItemModuleBase). So base parameters can be found there.

This modules creates a menu track.

## Module name

The name of the module you use as the meta of the module definition is 'HeistMusic' or 'HeistMusicModule' if `_force_search` is set to true in the module definition.

## XML Structure
```xml
<HeistMusic id directory>
    <event name source/>
</HeistMusic>
```

### `<HeistMusic ...>`
|Parameter|Type|Description|
|--|--|--|
|id|String|The ID of the track. This has to be unique|
|volume|Float|The volume of the music (from 0 to 1)|

### `<event name source>`
|Parameter|Type|Description|
|--|--|--|
|name|String|The name of the event. At the moment it can only be `setup` for stealth, `anticipation` for build up, `assault` and `control`| 
|source|String|The path to the .ogg file that the track should play in the event|
|start_source|String|Optional path to sound to play before playing `source`|
|alt_source|String|Alternative sound to play by chance, like `source` you must provide a path to the .ogg file|
|alt_chance|Float|The chance of the alternative sound to play. Defaults to 0.1|
|alt_start_source|String|Like `alt_source` but for `start_source`|

## Example

This example is what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)

```xml
<table name="my_heist_music_name">
    <Localization directory="loc" default="en.txt"/>
    <HeistMusic id="my_heist_music_name" directory="sounds">
        <event name="setup" source="stealth.ogg"/>
        <event name="anticipation" source="buildup.ogg"/>
        <event name="assault" source="assault.ogg"/>
        <event name="control" source="control.ogg"/>
    </HeistMusic>
</table>
```

This will add the track. You will still need to localize the name of the track. In this case menu_jukebox_my_heist_music_name and menu_jukebox_screen_my_heist_music_name will need to be localized.

### Template
Download template here: https://modworkshop.net/mydownloads.php?action=view_down&did=21651

## Functions
### Get
|Function|Return Type|Description|
|--|--|--|
|MakeBuffer(String source)|XAudioBuffer|Called by RegisterHook to create an XAudio buffer|