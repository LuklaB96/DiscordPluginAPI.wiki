#

# Basics

The SQLite library was used to build the database. We can use methods already implemented in the bot that use the IDatabase interface. We can also create our own IDatabase implementation or use another database.

## Creating tables

To create a table, simply use the built-in Dictionary object in the IPlugin interface:
```csharp
public Dictionary<string, string> DatabaseTableProperties => new()
{
    ["settings"] = "guild_id TEXT PRIMARY KEY, prefix TEXT",
    ["message_list"] = "message_id TEXT PRIMARY KEY, message_content TEXT, author_id TEXT"
};
```
The bot will use the above data to create queries whose implementation looks like this:
```csharp
string table = "CREATE TABLE IF NOT EXISTS " + pluginName + "_" + tableName + " (" + columnProperties + ")";
```

The final query will look like this:
```mysql
CREATE TABLE IF NOT EXISTS ExamplePlugin_settings ("guild_id TEXT PRIMARY KEY, prefix TEXT")
```

The above solution was created with name conflicts in mind. The name of our plugin is unique, and if we use an already used one, the bot will change the name to another one anyway.

## Parameters

Each query is protected against [sql injection](https://learn.microsoft.com/en-us/dotnet/standard/data/sqlite/parameters). This forces us to bind the parameters using the functionality built into SQLite. This is made easier by the QueryParametersBuilder class, let's look at this example query:
```csharp
string query = "INSERT INTO #messages (message_id, user_id, created_at) VALUES (@MessageId, @UserId, @CreatedAt)";
```

Now we need to bind these parameters to the values @MessadeId, @UserId, @CreatedAt:

```csharp
ulong messageId = 57623982;
ulong userId = 7923874;
DateTimeOffset createdAt = DateTimeOffset.UtcNow;

QueryParametersBuilder parameters = new();
parameters.Add("@MessageId",messageId.ToString());
parameters.Add("@UserId",userId.ToString());
parameters.Add("@CreatedAt",createdAt.ToString());
```

Full code should looks like this:
```csharp
string query = $"INSERT INTO #messages (message_id, user_id, created_at) VALUES (@MessageId, @UserId, @CreatedAt)";
ulong messageId = 57623982;
ulong userId = 7923874;
DateTimeOffset createdAt = DateTimeOffset.UtcNow;

QueryParametersBuilder parameters = new();
parameters.Add("@MessageId",messageId.ToString());
parameters.Add("@UserId",userId.ToString());
parameters.Add("@CreatedAt",createdAt.ToString());

var result = await Database.InsertQueryAsync(query, parameters, Config);
```

## Queries

The query syntax is the same as in the case of the SQLite standard, except that it is now possible to use the "#" symbol to automatically refer to the name of our plugin. If our plugin is called ExamplePlugin and we have created a settings table, the bot will automatically create a unique name ExamplePlugin_settings if it has been configured correctly. So actually #settings = ExamplePlugin_Settings. If we do not want to use the "#" symbol, we can refer to the full table name ourselves, remembering that we do not know for 100% whether our plugin will receive this exact name.

## Single operations

Single operations such as Insert, Update, Delete and Select can be performed thanks to the built-in InsertQueryAsync, UpdateQueryAsync, DeleteQueryAsync and SelectQueryAsync functions. All these functions have exactly the same set of parameters:

```csharp
string query
QueryParametersBuilder parameters
Config config
```
When using the "#" symbol to obtain the full table name, it is necessary to provide the [config]() parameter, otherwise the bot will not be able to obtain full information about our plugin and will throw an Exception.

## Transactions

It is recommended to use transactions to execute more queries. In this case we need to use InsertTransactionQueryAsync, UpdateTransactionQueryAsync or DeleteTransactionQueryAsync. We can use supporting classes: DatabaseTransactionBuilder and QueryParameterBuilder.

Each query to the database is also a key to our parameters in the collection. As you might guess, each query must be unique. We can create unique queries, for example with a simple for loop:

Let's assume that we have a collection of Message objects.
```csharp
List<Message> Messages = new();
DatabaseTransactionBuilder transactionBuilder = new();
for (int i = 0; i < Messages.Count; i++)
{
    try
    {
        QueryParametersBuilder parameters = new();
        string query = $"INSERT INTO #messages (message_id, user_id, created_at) VALUES (@MessageId{i}, @UserId{i}, @CreatedAt{i})";
        string json = JsonSerializer.Serialize(Messages[i]);

        parameters.Add($"@MessageId{i}", Messages[i].Id.ToString());
        parameters.Add($"@UserId{i}", Messages[i].User.Id.ToString());
        parameters.Add($"@CreatedAt{i}", Messages[i].CreatedAt.ToString());

        transactionBuilder.Add(query, parameters.GetAll());
    }
    catch(Exception ex)
    {
        Console.WriteLine(ex.ToString());
    }
}
var result = await Database.InsertTransactionQueryAsync(transactionBuilder: transactionBuilder, config: Config);
```

If you don't like the built-in solution, you can use an additional parameter that each transaction method has:
```csharp
Dictionary<string, List<KeyValuePair<string, string>>> queries = new();
```