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



