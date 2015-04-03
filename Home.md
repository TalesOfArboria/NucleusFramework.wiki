# NucleusFramework wiki
***

## What is NucleusFramework
Nucleus is a rapid development library and centralized plugin service provider for Bukkit/Spigot based Minecraft plugins. The library is _currently under development_ and has not been released yet.

## Key Services and Features

**Command Library**

The command library was designed to take care of most of the leg work of implementing commands. It allows you to worry more about what the command is supposed to do and less about handling common errors, messages, help and command structure. The command library is designed to help create a universal command architecture so that once players figure out how to use commands in one plugin, they can easily figure out any command on any other plugin that implements the command library.

**Centralized Region management**

Nucleus comes with abstract regions designed to work with the global region manager which automatically register the region and provides methods for handling player enter and leave events in the region. There are also abstract regions for dynamically building inside a region, saving and restoring a region, and creating multiple snapshots of a region.

The centralized region management allows a single instance to perform efficient region lookups, instead of having multiple plugins competing for CPU time to perform the same task.

It also allows any plugin to find a region based on location and possibly use the region for its own purposes (the global manager only returns readonly region instances). An example of this would be a store plugin whose owner is set by the owner of a region created by a region rental plugin. Neither plugin has to know the other exists, only that the region exists.

**Common provider API's**

Nucleus has API's for different provider services which server owners can change out. Most of the providers have a lightweight default implementation. There are provider API's for the following services:

 * Bank Items - Banking using inventory items
 * Economy - Currency transactions
 * Friends - Levels of friendship between players
 * Jail - A place to keep the misbehaved
 * Kits - Entity/Player equipment kits
 * NPC - Non-playable characters
 * Permissions - How could this not be here.
 * Player Lookup - Used by plugins to find player names from ID's and vice versa.
 * Region Selection - Because admins don't need 20 different ways to select a region.
 * Storage - Disk based data storage

**Language Localization**

This is probably something that most developers don't even think about, or are hesitant to implement because of the extra hassle. While it's still easier to simply hard code text, Nucleus offers a way to localize text that makes it easier to develop and maintain.

By localizing the text in your plugin, you make it easier to change the language or even just make adjustments to what the plugin messages say.

**Scripting**

Nucleus provides centralized script and script engine management. It allows adding new script engines by simply adding the engine jar to the plugins/NucleusFramework/scripts/engines folder. It also allows plugins to register script API's so that they can be easily accessed by the scripts that need them. 

Nucleus maintains a single instance of a scripting engine (per engine), and uses scopes to separate different scripts. Scripts that should not be parsed can be placed into the plugins/NucleusFramework/scripts/includes folder and access by including them in the automatically parsed scripts. This allows better structuring and organizing of scripts.

Scripts can also be reloaded without restarting the server. (Assuming the scripts use properly implemented script API's to insert scripted objects into Java's side)

**Views**

A view library is provided that takes care of the nitty gritty details of implementing a view based (crafting tables, inventories, etc) GUI or menu system.

**Sound Manager**

The sound manager provides a way of playing and tracking resource pack sounds to players. It requires that a file be created that specifies information about the sounds included in the resource pack, including the duration. Once the file is created, the sound manager uses the information to play sound effects and music to players while tracking the duration to know when the sound ends. The sounds library also includes a playlist class and transcripting so that voice audio can be transcribed into the chat.

**Signs**

Instead of worrying about when a player clicks a sign and parsing out the header, the sign library allows you to manage and easily implement new types of clickable signs. The signs can be easily saved, so they can be restored or have the text changed (as in a status sign) while preserving the original information.

**Too many other utilities**

And of course, there are the many many utilities provided.

As a plugin developer, by taking advantage of the centralized services and features of Nucleus you can make your plugins more convenient to use and easier to make.






