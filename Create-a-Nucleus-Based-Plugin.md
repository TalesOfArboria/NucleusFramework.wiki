In order to fully utilize Nucleus features, Bukkit plugins should extend the abstract class NucleusPlugin. Extending this class automatically registers your plugin as a Nucleus plugin and provides plugin specific services.

The plugin is still a Bukkit plugin. It is simply being extended by Nucleus.

    import com.jcwhatever.nucleus.NucleusPlugin;
    import com.jcwhatever.nucleus.storage.IDataNode;
    import com.jcwhatever.nucleus.managed.language.ILanguageContext;
    import com.jcwhatever.nucleus.managed.messaging.IMessenger;
    import com.jcwhatever.nucleus.commands.CommandDispatcher;
    
    import org.bukkit.ChatColor;

    public class MyPlugin extends NucleusPlugin {

        @Override
        public String getChatPrefix() {
            return ChatColor.YELLOW + "[MyPlugin] " + ChatColor.RESET;
        }

        @Override
        public String getConsolePrefix() {
            return "[MyPlugin] ";
        }

        @Override
        protected void onEnablePlugin() {

            // registering your command dispatcher and commands
            CommandDispatcher commands = new CommandDispatcher(this);
            commands.registerCommand(MyCommand.class);

            registerCommands(commands);

            // A utility method that accepts and registers one or 
            // more event listeners to register.
            registerEventListeners(new BukkitEventListener1(), 
                                   new BukkitEventListener2());

            // Retrieving the plugins config data file
            IDataNode config = getDataNode();

            // Retrieve the plugins messenger which displays text with
            // the plugins chat prefix and adds formatting capabilities.
            IMessenger msg = getMessenger();

            // Retrieve the plugins anonymous messenger which display text
            // without the chat prefix.
            IMessenger anonMsg = getAnonMessenger();

            /*
             * Example of messenger usage.
             *
             * msg.tell(player, "{GREEN}Hello {BLUE}{0}!", player.getName());
             *
             * Which would display (Assuming the players name is 'playerName'):
             *
             * [MyPlugin] Hello playerName!
             *
             * (And of course the message would have color in it)
             */

            // Retrieve the plugins language context used for localization.
            ILanguageContext lang = getLanguageContext();
        }

        @Override
        protected void onDisablePlugin() {
            // do disable stuff here
        }
    }

## The isLoaded Method
The NucleusPlugin class adds the `isLoaded` method to the plugin. This normally returns the result from the plugins `isEnabled` method. However, if your plugin will not be ready by the time the `onEnablePlugin` method completes, you can override the `isLoaded` method to ensure it only returns true when ready. 

The plugin not being ready by the time the `onEnablePlugin` method is complete can occur if loading is done on a separate thread or is scheduled to be performed later. 

The `isLoaded` method should be used instead of `isEnabled` when checking other NucleusPlugin based plugins. In addition, the scripting API includes an API for script dependencies. If a script is dependent on your plugin, the `isLoaded` method is used to ensure the script is not run until your plugin is ready.

    @Override
    public boolean isLoaded() {
        return super.isLoaded() && isMyPluginReady;
    }

## The Constructor
If you need to perform actions in the constructor of the plugin, it is recommended you override the `onInit` method.

    @Override
    protected void onInit() {
        // things that must be done in the constructor
    }

## Debugging
Whenever the plugins messenger is used to send a debug message to the console, the plugins `isDebugging` method is checked first. If it returns false, the message will not be sent. Debugging can be turned on and off by calling the plugins `setDebugging` method or by modifying the plugins config file to include `debug: true`.