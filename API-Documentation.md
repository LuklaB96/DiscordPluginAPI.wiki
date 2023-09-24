#

## Slash commands

To be able to handle commands, we need to implement the IPluginCommands interface, which looks like this:\

```csharp
public async Task<object> UserCommandExecuted(SocketUserCommand command)
{
    throw new NotImplementedException();
}
public async Task<object> ExecuteSlashCommand(SocketSlashCommand command)
{
    throw new NotImplementedException();
}
public async Task<object> MessageCommandExecuted(SocketMessageCommand command)
{
    throw new NotImplementedException();
}
```
Let's just focus on the ExecuteSlashCommand function, our client knows in advance which command belongs to our plugin. There is nothing special here, working with previously created commands is practically the same as in the Discord.Net documentation:

```csharp
public async Task<object> ExecuteSlashCommand(SocketSlashCommand command)
{
    string commandName = command.Data.Name;
    if(commandName == "ping")
    {
        await command.RespondAsync("pong!",ephemeral: true);
    }
    else if(commandName == "hello")
    {
        await command.RespondAsync("world!",ephemeral: true);
    }
    return null;
}
```
This function have object return type. You can return an object with the message which type it is IMessage, RestInteractionMessage or RestUserMessage.
This is mainly to save the message that the bot sent to the database and be able to easily identify it later.

In this case:

```csharp
RestInteractionMessage msg = await command.GetOriginalResponseAsync();
return msg;
```
## Messages

The IPluginMessages interface implementation:

```csharp
public async Task<Task> MessageBulkDeleted(IReadOnlyCollection<Cacheable<IMessage, ulong>> messages, Cacheable<IMessageChannel, ulong> channel)
{
    throw new NotImplementedException();
}

public async Task<Task> MessageDeleted(Cacheable<IMessage, ulong> message, Cacheable<IMessageChannel, ulong> channel)
{
    throw new NotImplementedException();
}

public async Task<Task> MessageReceived(SocketMessage message)
{
    throw new NotImplementedException();
}

public async Task<Task> MessageUpdated(Cacheable<IMessage, ulong> messageOld, SocketMessage messageNew, ISocketMessageChannel channel)
{
    throw new NotImplementedException();
}
```
This is a simple implementation exactly the same as Discord.net. More information [here](https://discordnet.dev/api/Discord.WebSocket.SocketMessage.html)

## Components

The client will not send information about a component if it is not directly identified with our plugin.

Let's create a basic button for example:

```csharp
var builder = new ComponentBuilder().WithButton("Button", "custom-id",ButtonStyle.Success);
```
In order for the client to correctly identify this button, we need to use a prefix system. At the beginning of the custom ID of our button, we add a prefix in the form of the name of our plugin and an underscore:

```csharp
string customComponentId = $"{Name}_custom-id";
var builder = new ComponentBuilder().WithButton("Button", customComponentId, ButtonStyle.Success);
```
And that's it, each plugin uses an interface that implements the Name variable. This feature may be removed someday.

## Channels

The IPluginChannels implementation:

```csharp
public async Task<Task> ChannelCreated(SocketChannel channel)
{
    throw new NotImplementedException();
}

public async Task<Task> ChannelDestroyed(SocketChannel channel)
{
    throw new NotImplementedException();
}

public async Task<Task> ChannelUpdated(SocketChannel channelOld, SocketChannel channelNew)
{
    throw new NotImplementedException();
}
```

More information [here](https://discordnet.dev/api/Discord.WebSocket.SocketChannel.html)

## Users

The IPluginUsers implementation:

```csharp
public async Task<Task> OnUserVoiceStateUpdated(SocketUser user, SocketVoiceState oldState, SocketVoiceState newState)
{
    throw new NotImplementedException();
}
public async Task<Task> UserJoinedGuild(SocketGuildUser user)
{
    throw new NotImplementedException();
}
```

More information [here](https://discordnet.dev/api/Discord.WebSocket.SocketUser.html)

## Reactions

The IPluginReactions implementation:

```csharp
public async Task<Task> HandleReactionsRemovedForEmote(Cacheable<IUserMessage, ulong> message, Cacheable<IMessageChannel, ulong> channel, IEmote emote)
{
    throw new NotImplementedException();
}
public async Task<Task> ReactionAdded(IUserMessage message, Cacheable<IMessageChannel, ulong> channel, SocketReaction reaction)
{
    throw new NotImplementedException();
}

public async Task<Task> ReactionRemoved(IUserMessage message, Cacheable<IMessageChannel, ulong> channel, SocketReaction reaction)
{
    throw new NotImplementedException();
}

public async Task<Task> ReactionsCleared(IUserMessage message, Cacheable<IMessageChannel, ulong> channel)
{
    throw new NotImplementedException();
}
```

More information [here](https://discordnet.dev/api/Discord.WebSocket.SocketReaction.html)

## Modals
(Not fully implemented yet)
The IPluginModals implementation:

```csharp
public ModalBuilder[] ModalBuilders => throw new NotImplementedException();
public async Task<Task> ModalSubmitted(SocketModal modal)
{
    throw new NotImplementedException();
}
```

More information [here](https://discordnet.dev/api/Discord.WebSocket.SocketModal.html)