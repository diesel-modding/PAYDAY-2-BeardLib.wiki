Updated for version 4.0

# BeardLib.Utils.Sync Class
A class used for synching things between BeardLib clients. From weapons to maps!

### Functions
|Function|Return Type|Description
|--|--|--|
|GetBasedOnFactoryId(String id, Table wep)|String|Returns the based on factory of a weapon with factory id `id`. `wep` is an optional parameter to give the weapon tweakdata from which the function will search the based on|
|CleanOutfitString(String str, Boolean is_henchman)|String|Cleans outfit string `str` from custom content. `is_henchman` is for AI outfits|
|DownloadMap(level_name, job_id, udata, done_callback)|None|Opens a dialog to download a map, level_name is a string that should show in the dialog, update_key is the download id from modworkshop and done_callback is used in BeardLib to let the game know that the user has installed the map and it's safe to proceed|
