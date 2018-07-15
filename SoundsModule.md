

# Module Definition

The module is inherited from [ModuleBase](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ModuleBase). So base parameters can be found there.

This module requires SuperBLT to be installed or else the sounds will not load
http://superblt.znix.xyz/

## Module name

The name of the module you use as the meta of the module definition is 'Sounds' or 'SoundsModule' if `_force_search` is set to true in the module definition.

## XML Structure

```xml
<Sounds directory prefix load_on_play unload auto_pause relative dont_store_float>
	<sound id stop_id prefix load_on_play unload auto_pause relative dont_store_float full_path/>
	<sounds directory ...>
	</sounds>
</Sounds>
```
### Only `sound` node
* `id` The id of the sound, can be found in tweak datas and in here https://docs.google.com/spreadsheets/d/1m0LBg2PKpB-bnWfOFj40AglCI1dLmAHLH3ydi3Y7uz8/edit?pli=1#gid=821157629 don't forget the prefix if there is.
* `path` The path to the sound file (Has to be OGG format). The final directory will be *Mod Path + Directory + Path*
Mod path is your mod path, `directory` is the directory value of `Sounds` node that holds the sound and `path` is the path to the sound file itself, usually used as a file name.
* `stop_id` An id that should stop the sound like g18c_stop. if not defined, the stop id will be the id + "_stop"
### Only `Sounds` node
* `directory` Directory of the sounds (Full explanation in the `path` value)
### Both`Sound` and `Sounds` node
*those values are mostly optional*
*if defined from the sounds node, all sounds inside it will inherit the value*
* `prefix` The prefix of the sound. Some sounds in Payday 2 are separated by a "prefix" this lets you have multiple voices for heisters and many more things.
* `load_on_play` By default the module will load the sounds as soon as the module itself loads(or if inside level module, when the level itself loads) you can change that so the sound is loaded only when it's played first, don't use that for heavy in file size sounds.
* `unload` By default when the game loads to main menu or into a game it will unload all previously loaded sounds, you can set this to false to disable it.
* `auto_pause` Normally custom sounds auto pause automatically if they're 3D sounds(being played from a 3D position or linked to a unit) you can disable that if you set this value to false, you can also set this to true if you want 2D sounds to pause.
* `relative` Sets whether the sound is 2D(true) or 3D(false), this is mostly automatic and shouldn't be changed.
* `dont_store_float` To solve the issue of networked sound ids, Beardlib stores the networked sound ids of custom sounds, you can set this to true to not store it(if you're 100% sure that your sound isn't going to be synced).
* `full_path` The full path(from Payday 2's directory) to the sound.  Unless you need to be highly specific, don't use this value.
## Example
This example is what you would put inside your main node within your [mod config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config)


```xml
<Sounds direcotry="sounds">
	<sounds directory="m4" prefix="regular">
		<sound id="m4_fire_single" path="fire.ogg"/>
		<sound id="m4_tighten" path="enter_sight.ogg"/>
		<sound id="m4_fire_single" path="fire.ogg" prefix="suppressed_a"/>
	</sounds>
</Sounds>
```

This replaces the m4 sounds. Due to how SuperBLT loops the sounds, you should either define use_fix in the sounds section of your custom weapon or use the autofire sound fix mod: https://modworkshop.net/mydownloads.php?action=view_down&did=20403

# Functions
## SoundsModule:ReadSounds(data, prev_dir)
Called by the init function to load the sounds into the CustomSoundManager and is called if it finds the "sounds" meta inside the config.
