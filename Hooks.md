## What are hooks?
Hooks is a more convenient way of hooking into functions, used by both gamemodes and plugins.
Hooks are used for non-vital functions, for instance: OnEject. A gamemode does not need an OnEject function to work, so its turned into a hook.

## How are plugins affected?
Plugins in CE classic had to register themselves as overriding or non overriding, and could not override some functions while having some only running ontop of others. Plugins in CE now can determine whether or not a hook is overriding something just by simply returning a non-nil value.

## How to utilize a hook

Using a hook is simple, just call CE_AddHook with the name of the hook and the function. 
(Example: [image to code example because githubs stupid](https://cdn.discordapp.com/attachments/895455865543479297/895476602614452244/unknown.png))

Hooks can only be added once, so be careful and don't try to add more then one to the same function!