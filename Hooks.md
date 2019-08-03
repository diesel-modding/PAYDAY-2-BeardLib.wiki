Updated for version 3.38

This page assumes you already have some knowledge in lua and payday 2 lua structure. The functions like almost everywhere are class functions so you'd call them like Hooks:QuickClass(...)

#  Hooks

Already an existing class in BLT. BeardLib adds a few useful functions to it.
https://payday-2-blt-docs.readthedocs.io/en/latest/lua/hooks/

## Functions

|Function|Description
|--|--|
|RemovePostHookWithObject(Table object, String id)|Removes a post hook with the id `id`. Added since BLT didn't have such function. `object` is of course, the class you want to add hooks to|
|RemovePreHookWithObject(object, id)|Removes a pre hook with the id `id`|
|QuickClass(hooks_name)|Returns a class that has functions for quicker hooking. `hook_name` is the name that will prefix to each hook you add. The functions are: `Post(object, func_name, hook_func)`, `Pre(object, func_name, hook_func)`, `RemovePost(object, func_name)`, and `RemovePre(object, func_name)`. `object` is the class you want to add hooks to, `func_name` is the function name you want to hook to, and `hook_func` is the function that should run in post or pre hook|
|LazyClass(object, hooks_name)|Like `QuickClass` but lazier! This one takes an object with `hooks_name`. `object` is the class you want to add hooks to. Because of that, the functions don't have a class parameter so: `Post(func_name, hook_func)`, `Pre(func_name, hook_func)`, `RemovePost(func_name)`, and `RemovePre(func_name)`. There's an additional function to set the class which is `SetClass(object)`|