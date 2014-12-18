# GenericsLib for Spigot 1.8 wiki
***

## What is GenericsLib
GenericsLib is a rapid development library and centralized plugin service provider for Bukkit/Spigot based Minecraft plugins. The library is _currently under development_ and has not been released yet.

## Key Services and Features

**Command Library**

The command library was designed to take care of most of the leg work of implementing commands. It allows you to worry more about what the command is supposed to do and less about handling common errors, messages, help and command structure. The command library is designed to help create a universal command architecture so that once players figure out how to use commands in one plugin, they can easily figure out any command on any other plugin that implements the command library.

**Centralized Region management**

GenericsLib comes with abstract regions designed to work with the global region manager which automatically register the region and provides methods for handling player enter and leave events in the region. There are also abstract regions for dynamically building inside a region, saving and restoring a region, and creating multiple snapshots of a region.

The centralized region management allows a single instance to perform efficient region lookups, instead of having multiple plugins competing for CPU time to perform the same task.

Allows any plugin to find a region based on location and possibly use the region for its own purposes (the global manager only returns readonly region instances). An example of this would be a store plugin whose owner is set by the owner of a region created by a region rental plugin. Neither plugin has to know the other exists, only that the region exists.

**Jails**

GenericsLib has a default implementation of a JailManager, but any plugin can create a new instance to use exclusively. The centralized jail management allows multiple plugins that use GenericsLib to easily find and use the servers jail.

**Item Bank**

The item bank is a repository of items for a player. If a plugin needs to be sure that an item will be given to a player, even if the player is not online, the item bank is the place to deposit it. On its own, there is not currently a way for players to retrieve items from the item bank except to use an external plugin which can help players retrieve/view the item bank account.

**Language Localization**

This is probably something that most developers don't even think about, or are hesitant to implement because of the extra hassle. While it's still easier to simply hard code text, GenericsLib offers a way to localize text that makes it easier to develop and maintain.

By localizing the text in your plugin, you make it easier to change the language or even just make adjustments to what the plugin messages say.

**Scripting**

GenericsLib provides centralized script and script engine management. It allows adding new script engines by simply adding the engine jar to the plugins/GenericsLib/scripts/engines folder. It also allows plugins to register script API's so that they can be easily accessed by the scripts that need them. 

GenericsLib maintains a single instance of a scripting engine (per engine), and uses scopes to separate different scripts. Scripts that should not be parsed can be placed into the plugins/GenericsLib/scripts/includes folder and access by including them in the automatically parsed scripts. This allows better structuring and organizing of scripts.

Scripts can also be reloaded without restarting the server. (Assuming the scripts use properly implemented script API's to insert scripted objects into Java's side)

**Views**

A view library is provided that takes care of the nitty gritty details of implementing a view based (crafting tables, inventories, etc) GUI or menu system.

**Sound Manager**

The sound manager provides a way of playing and tracking resource pack sounds to players. It requires that a file be created that specifies information about the sounds included in the resource pack, including the duration. Once the file is created, the sound manager uses the information to play sound effects and music to players while tracking the duration to know when the sound ends. The sounds library also includes a playlist class and transcripting so that voice audio can be transcribed into the chat.

**Signs**

Instead of worrying about when a player clicks a sign and parsing out the header, the sign library allows you to manage and easily implement new types of clickable signs. The signs can be easily saved, so they can be restored or have the text changed (as in a status sign) while preserving the original information.

**Kits**

While you can easily implement the GenericsLibs Kit library for your plugins own use, GenericsLib also has its own  kit manager and commands to allow server operators to create kits in a central location that they can use in any plugin that uses the GenericsLib kit manager. This can reduce the amount of time spent creating or changing the same kit that is used in multiple plugins.

**Permissions**

GenericsLib does not implement permissions but provides an interface for connecting permissions plugins. The library already includes an interface for Vault. In addition, the permissions library can register permissions in batches to improve performance. As of this writing, registering a permission with Bukkit causes a recalculation that can cause incredible startup performance issues. If you have to register a large number of permissions (i.e. per item crafting permissions), using the permissions library's batch feature can bypass the per permission calculation and ensure the calculations are performed once the batch operation is complete.

**Too many other utilities**

And of course, there are the many many utilities provided.

As a plugin developer, by taking advantage of the centralized services and features of GenericsLib you can make your plugins more convenient to use and easier to make.






