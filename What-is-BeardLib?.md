# Summary
The purpose of BeardLib is to provide tools for modders to create quality and more advanced mods without repetitive implementation of basic or advanced features. The original version primarily included support for 'replacing' Script Files at Runtime through LUA. This is achieved through intercepting the 'PackageManager:script_data' function which the entire game uses to obtain lua tables from a particular Script File. If a mod has setup a particular Script File to be modified/replaced/added then that will happen when the game attempts to retrieve data from that file.
Currently BeardLib supports a lot more than what I mentioned above, it is now a mod framework through the use of the ['Module System!'](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config). The module system works as a way of allowing mods to have particular features without a lot of manual implementation. Some may seem pretty basic, such as the 'LocalizationModule' but in practice is very helpful. Through the module system, modules for the 'adding' of content have been created. These exist for items such as Masks all the way to Weapons. These work through a 'Spoofing' system which will show default items for peers that do not have the added content, but will show the correct item if they do have it.

# F.A.Q

## What are Script Files?
Script Files are effectively compiled (XML files/data tables).
#### Why are they not kept raw?
With the XML format, a lot of information is repeated in various places. i.e. Node definitions. With this format, the size of the game's assets can be reduced. It is not anything ground-breaking, but every byte counts.

## My game is crashing and the Script Stack says 'mods/BeardLib/Hooks/CoreSystem.lua LXX'
That lua file is used as the point of 'intercepting' various game functions to allow for certain features to work. If you go to the line mentioned, most likely it is a 'self:FUNCTION' call. These are the calls that call the original function after what BeardLib does has been finished. Therefore, the crash is not BeardLib's fault and the Script Stack should be considered as one ignoring that line. There is nothing I can do about this issue as intercepting a game engine function to add features will always harm the stack.

## My game crashes and I think BeardLib is the cause!
Please read the above question, if your crash does not fit into that bracket, please post an issue on this repository.

## What does BeardLib do on its own?
BeardLib does very little unless a mod is using some of its features. The only noticeable thing you will see if you are not using any mods that use BeardLib, is a 'BeardLib Main Menu' in the Options menu which is used by the [BeardLib Editor](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib-Editor) as an access point for the editor features.

## Where did the ScriptData Converter and the Environment Editor go?
They are now part of the [BeardLib Editor](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib-Editor)!

## How can I create my own modules for BeardLib?
Currently it is not possible to create your own custom modules, due to when they are loaded & used. However this is being worked on and will be possible in the future.

## I would like to contribute to BeardLib, what do I do?
You should create a fork of this repository, once you have made your changes/additions you should create a pull request to the main repository. If you have some else in mind, then please contact me at simon@lastbullet.net

## How can I use BeardLib's awesome features?
Read [Implementing into your mod](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Implementing-into-your-mod)