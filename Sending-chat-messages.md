A Nucleus based plugin is given two chat message providers. One appends a chat prefix to the messages and one does not. They can be accessed from within your plugin using the `getMessenger` and `getAnonMessenger` methods

To make using the messenger easier, you can create a static class to access your plugins messenger. [An example is provided here](https://gist.github.com/JCThePants/a8b23b28304a7c4bca9a).

The messenger methods all have optional format arguments. These are used to insert variables into your text. The index of the argument in the var argument is surrounded with curly braces to indicate you want the string value of the argument inserted into the message.

The following are examples of this using the static class from the link above.

    String f = "first";
    String s = "second";
    String t = "third";
    Msg.tell(player, "{0}, {1}, {2}", f, s, t);

    OUTPUT:
    [MyChatPrefix] first, second, third

The same argument can be reused.

    Msg.tell(player, "{0}, {0}, {0}, {0}", player.getName());

    OUTPUT:
    [MyChatPrefix] playerName, playerName, playerName, playerName

In addition, color names are also converted:

    int i = 10;
    Msg.tell(player, "{RED}red: {BLUE}{0}", i);

    OUTPUT:
    [MyChatPrefix] red: 10

The color tag must be in uppercase or it will be ignored.
Possible color tags are: 

    {AQUA}  
    {BLACK}  
    {BLUE}  
    {BOLD}  
    {DARK_AQUA}  
    {DARK_BLUE}
    {DARK_GRAY}
    {DARK_GREEN}
    {DARK_PURPLE}
    {DARK_RED}
    {GOLD}
    {GRAY}
    {GREEN}
    {ITALIC}
    {LIGHT_PURPLE}
    {MAGIC}
    {RED}
    {RESET}
    {STRIKETHROUGH}
    {UNDERLINE}
    {WHITE}
    {YELLOW}

