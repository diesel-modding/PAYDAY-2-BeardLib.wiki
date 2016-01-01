ScriptData is the base class that is used by the classes such as EnvironmentData, SequenceData and ContinentData. This page will detail the base functions and how to use them which will also apply to the classes mentioned above that inherit these functions.

# Functions

## ScriptData:AddHooks()

This function is called by the constructor of the class, so it does not normally need to be called. However it is used to add the Hook which is used to take in incoming ScriptData. So modifying this in your own class should mean it includes the registration of the `BeardLibPreProcessScriptData`.

## ScriptData:ProcessScriptData(data, path, extension)

This is the function that the registered hook (Mentioned above) calls when it receives new Script Data.
* `data` is a lua table containing the data that has been taken in from the ScriptData file
* `path` is the Idstring representation of the filepath that is currently being processed (without extension)
* `extension` is the Idstring representation of the extension of the filepath that is currently being processed