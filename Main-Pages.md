#

## Minimum requirements
* Net 6.0
* Discord.Net.Core (minimum 3.12.0)
* Discord.Net.Rest (minimum 3.12.0)
* Discord.Net.WebSocket (minimum 3.12.0)

## First Plugin

1. Create new Class Library project in visual studio, target framework is .Net 7.0 (Older frameworks are supported by bot for now, later Discord.Net v4 will require minimum .Net 6.0). 
2. Add to your project DiscordPluginAPI.dll assembly reference, and all dependencies listed in minimum requirements.

Each plugin must have one class that uses the IPlugin interface. Basic implementation looks like this:

```csharp
using Discord;
using Discord.WebSocket;
using DiscordPluginAPI;
using DiscordPluginAPI.Interfaces;

namespace ExamplePlugin
{
    public class ExamplePlugin : IPlugin
    {
        public ILogger Logger { get => throw new NotImplementedException(); set => throw new NotImplementedException(); }
        public string Name { get => throw new NotImplementedException(); set => throw new NotImplementedException(); }

        public CommandType commandType => throw new NotImplementedException();

        public bool ConfigRequired => throw new NotImplementedException();

        public bool DatabaseRequired => throw new NotImplementedException();

        public DiscordSocketClient Client { get => throw new NotImplementedException(); set => throw new NotImplementedException(); }
        public Config Config { get => throw new NotImplementedException(); set => throw new NotImplementedException(); }
        public List<SocketGuild> guilds { get => throw new NotImplementedException(); set => throw new NotImplementedException(); }

        public Dictionary<string, string> DatabaseTableProperties => throw new NotImplementedException();

        public List<string> PrefixCommands => throw new NotImplementedException();

        public SlashCommandBuilder[] slashCommandBuilder => throw new NotImplementedException();

        public Task<Task> ClientReady()
        {
            throw new NotImplementedException();
        }

        public Task<Task> Initalize(IDatabase database = null, ILogger logger = null)
        {
            throw new NotImplementedException();
        }

        public Task<Func<Task>> Update(SocketGuild guild)
        {
            throw new NotImplementedException();
        }
    }
}
```

This is what the correct implementation looks like:

```csharp
using Discord;
using Discord.WebSocket;
using DiscordPluginAPI;
using DiscordPluginAPI.Interfaces;

namespace ExamplePlugin
{
    public class ExamplePlugin : IPlugin
    {
        public ILogger Logger { get; set; }
        public IDatabase Database { get; set; }
        //Custom plugin name, otherwise assembly name.
        public string Name { get; set; }
        // What types of commands our plugin is using
        public CommandType commandType => CommandType.Slash;
        //not fully implemented yet, set to true.
        public bool ConfigRequired => true;
        //not fully implemented yet, set to true.
        public bool DatabaseRequired => true;
        //main client reference
        public DiscordSocketClient Client { get; set; }
        //config class, not fully implemented yet.
        public Config Config { get; set; }
        //list of guilds in which the bot works
        public List<SocketGuild> guilds { get; set; }
        /*
         * if we want to use an already implemented database, this is how we create new tables in our database.
         * example query with # symbol: INSERT INTO #settings (guild_id,prefix) VALUES ("123456789","!")
         * # symbol will be replaced by bot with current plugin name. You can also send a query using plugin Name variable:
         * INSERT INTO Name_settings (guild_id,prefix) VALUES ("123456789","!")
         */
        public Dictionary<string, string> DatabaseTableProperties => new()
        {
            ["settings"] = "guild_id TEXT PRIMARY KEY, prefix TEXT",
            ["message_list"] = "message_id TEXT PRIMARY KEY, message_content TEXT, author_id TEXT"
        };
        //outdated prefix command implementation, use slash commands instead.
        public List<string> PrefixCommands => throw new NotImplementedException();
        //this is how we implement slash commands
        public SlashCommandBuilder[] slashCommandBuilder => new SlashCommandBuilder[2]
        {
            new SlashCommandBuilder()
                .WithName("Ping")
                .WithDescription("Pong!"),
            new SlashCommandBuilder()
                .WithName("Hello!")
                .WithDescription("World!")
        };
        //At this point, we are sure that the bot has provided us with all the required objects and we can freely perform operations on them.
        public async Task<Task> ClientReady()
        {
            return Task.CompletedTask;
        }

        public async Task<Task> Initalize(IDatabase database = null, ILogger logger = null)
        {
            //basic setup
            Name = "ExamplePlugin";
            Database = database;
            Logger = logger;
            return Task.CompletedTask;
        }

        public async Task<Func<Task>> Update(SocketGuild guild)
        {
            return null;
        }
    }
}
```
For more information go to [API Documentation](https://github.com/LuklaB96/DiscordPluginAPI/wiki#api-documentation)


