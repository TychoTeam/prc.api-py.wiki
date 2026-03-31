This reference documents the latest version **ONLY**.

> [!NOTE]
> Throughout this documentation, we use question marks to mark fields as `optional?`.

> [!WARNING]
> You should initialize **ONLY ONE** client per project. Some features may **NOT** function otherwise. Preferably, use a shared file across the project.

###### Get started with the main client.
```python
from prc import PRC

client = PRC()
```

| **Parameter**         | **Type** | **Description**                                                                                                                                      |
|-----------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| `global_key?`         | `string` | PRC API global authorization key, if approved ([large-scale app program](https://apidocs.policeroleplay.community/for-developers/large-scale-apps)). |
| `default_server_key?` | `string` | Set a default client-wide private server key to use for the private server handler.                                                                  |

***
## Reset Global Key
The client exposes a method that uses the documented PRC global authorization key reset endpoint.

```python
async def client.reset_key() -> str
```

> [!WARNING]
> You **MUST** implement logic to store the new key outside of the running process to avoid permanently losing your global authorization key.

After resetting the global authorization key, the new key will be saved to the client.

## Private Servers
The private server handler allows you to interact with PRC [ER:LC private server HTTP APIs](https://apidocs.policeroleplay.community/for-developers/v2-api-reference).

###### Get started with the server handler.
```python
server = client.get_server()
```

| **Parameter**        | **Type**  | **Description**                                                                                                  | **Default**            |
|----------------------|-----------|------------------------------------------------------------------------------------------------------------------|------------------------|
| `server_key?`        | `string`  | Your server API key ([retrieve](https://apidocs.policeroleplay.community/#authentication)).                      | `[default_server_key]` |
| `ephemeral_ttl?`     | `float`   | How long, in seconds, ephemeral results (i.e, cached responses) are kept before expiring. Set to `0` to disable. | `0`                    |
| `ignore_global_key?` | `boolean` | Whether to avoid using the global authorization key provided on client initialization.                           | `False`                |


By default, all methods in the server handler are cached for `1` second. Since most data returned by the API is *not* live data and is usually cached for certain duration, this is the approach we recommended going with.  

As the package is built around a single shared client instance, any data cached by a server handler is automatically shared across all parts of the application that uses the same client. The example below clarifies this.

```python
async def one():
  server = client.get_server("xxx") # MUST be the same private server, even if the key was regenerated.
  query = await server.get_info()
  print(server.name) # same as query.name // "My Server"

# ... one()

async def two():
  server = client.get_server("xxx")
  print(server.name) # // "My Server"

# ... two()
```

This will work as long as the same main client is shared, even across different files.  

Each ER:LC *server* is assigned a unique ID on generation. This unique ID is the non-secret part of the *server key*. The server handler recognizes this unique ID and uses it in its cache; after regenerating a server key (via game server settings) and retrieving the server handler, all data will be properly cached PER server; not per key.

***

All fetching methods internally use `get_info`. This means that when fetching ANY type of data, the following information will always be up-to-date:

- `server.name`
- `server.owner`
- `server.co_owners`
- `server.player_count`
- `server.max_players`
- `server.join_code`
- `server.account_requirement`
- `server.team_balance`.

#### Get Server Information

> [!TIP]
> After fetching server info, you can access most properties directly from the server handler. (e.g. `server.name`)

```python
async def server.get_info() -> ServerQuery
```

You can toggle certain data types to be returned in the query or set `all` to `True` to return all server data in one request. The returned `ServerQuery` will include all data types you have toggled, which will otherwise be set to `None`.

This method will make only 1 request, practically allowing you to make batch requests.

#### Get Server Status

> [!TIP]
> After fetching server status, you can access most properties directly from the server handler. (e.g. `server.name`)

```python
async def server.get_status() -> ServerStatus
```

#### Get Server Players

> [!TIP]
> After fetching server players, `Server.player_count` and `Server.staff_count` will be updated.

```python
async def server.get_players() -> ServerPlayerList
```

`ServerPlayerList` is a custom `List` that implements useful helpers such as `find_player` and more.

#### Get Server Join Queue

> [!TIP]
> After fetching server the join queue, `Server.queue_count` will be updated.

```python
async def server.get_queue() -> QueuedPlayerList
```

`QueuedPlayerList` is a custom `List` that implements useful helpers such as `find_player`.

#### Get Server Bans

> [!WARNING]
> This method uses the v1 API, which is in maintenance mode. The v1 API may be discontinued in the future.

> [!CAUTION]
> Unfortunately, the API does not support pagination. Bans may include **thousands** of entries. While it makes things easier it can use up bandwidth pretty fast (a popular, heavily moderated private server with >15,000 bans can reach 300+ KBs per request). Use cautiously.

```python
async def server.get_bans() -> PlayerList
```

`PlayerList` is a custom `List` that implements useful helpers such as `find_player`.

#### Get Server Spawned Vehicles

> [!TIP]
> After fetching server vehicles and players (separately), `ServerPlayer.vehicle` will be accessible.

```python
async def server.get_vehicles() -> VehicleList
```

`VehicleList` is a custom `List` that implements useful helpers such as `by_owner`.

Vehicles in the API are a nightmare to work with. Thankfully, we spent some time and gathered a list of all vehicle names and models for strong typing support. This adds support for [IntelliSense](https://code.visualstudio.com/docs/editing/intellisense) [+ other code completion]. We have also implemented a parser that handles most edge-cases to make this list as accurate as possible.  

<img width="766" height="333" alt="image" src="https://github.com/user-attachments/assets/1835fb42-d279-4230-9cc6-ad583aacd175" />

A private server can have up to `max_players * 2` vehicles. Every player can have up to 2 vehicles; 1 primary, 1 secondary.  

**Terminology**
- The *full name* is the vehicle's full, unique release name (e.g. `1977 Arrow Phoenix Nationals`).
- The *model* is the vehicle's *possibly shared* model name, a model *may* have multiple releases (e.g. `Arrow Phoenix Nationals`).
- The *year* is the vehicle's "real" release year, it differentiates between a model's different releases (e.g. `1977`).
- A *primary* vehicle includes all vehicles in the game except *secondary* vehicles.
- A *secondary* vehicle is a vehicle that can be spawned alongside the *primary* vehicle, it includes ATVs, UTVs, the lawn mower and such.
- A *fictional* texture is a default game texture with any fictional department text (e.g. `Ghost` texture; has fictional text). All fictional textures are *default* textures but not all *default* textures are fictional. *Default* textures include fictional and non-fictional textures (e.g. `Undercover` texture; no fictional text).  


All vehicles will always have both a full name and a model. Some may not contain a year, meaning both the full name and the model will be equal.  
Vehicles are not unique within a private server; a server may have multiple vehicles with the same full name, model and such.  
Vehicles are only unique to the vehicle owner.  

Vehicle plates are not unique within a server.  

**The vehicles class can be used to:**  
1. check for specific vehicles - `vehicle.full_name == "2025 Pea Car"`
2. check for vehicle models - `vehicle.model == "Chevlon Camion PPV"` (matches all 3+ releases; 2000, 2008, etc.)
3. check for prestige (aka. exotic) vehicles - `vehicle.is_prestige() # True/False`.

#### Get All Server Staff

> [!TIP]
> After fetching server staff, `Server.total_staff_count` will be updated to the total count of unique staff (including owner).

```python
async def server.get_staff() -> ServerStaff
```

The player lists used in the different permission levels are not unique. A player may be a moderator, administrator and even a co-owner - all at the same time. The package does not change how the API works, but we added a handy `count` method to quickly count all unique staff as well as many useful helpers that allow you to access exactly what you want (e.g. `find_player` to get a player's highest permission).  

***

### Module: Server Logs
The `server.logs` module allows you to retrieve various logs from the server.

#### Get Access (Join/Leave) Logs

> [!TIP]
> After fetching server access logs and server players (separately), you can access the latest join date for a player at `ServerPlayer.joined_at`. The example below clarifies this.
> ```python
> query = await server.get_info(players=True, access_logs=True)
> players = query.players
> # await server.logs.get_access() - you can even get access logs later, order does not matter
> for player in players:
>   print(player.joined_at or "no log found :(") # // datetime.datetime(2025, 1, 1, 1, 1, 1, 100000)
> ```

```python
async def logs.get_access() -> List[AccessEntry]

```

#### Get Kill Logs

```python
async def logs.get_kills() -> List[KillEntry]
```

#### Get Command Logs

```python
async def logs.get_commands() -> List[CommandEntry]
```

Commands can be hard to work with. This is mostly due to how user input can be quite literally *anything* and not much sanitization is done by the game, hence parsing it perfectly is very challenging. `CommandEntry` tries to do exactly that.  
Each `CommandEntry` contains the author, entry log date/time, and a `Command` instance.  

> [!NOTE]
> While `Command` is shared between the server and webhook handlers, the parsing logic will vary. The package automatically handles this as command logs and webhook messages use different formatting.  

> [!NOTE]
> Command logs (both via API and webhook) are designed to work with built-in `:` staff commands only. Custom commands `;` only work with the [ER:LC Event Webhook](https://apidocs.policeroleplay.community/for-developers/v2-api-reference/event-webhook).  

> [!TIP]
> Wherever possible, we recommend using the webhook handler to handle incoming server commands rather than fetching command logs. Other than being able to handle commands in real time, command execution webhooks offer much cleaner and predictable formats - both approaches are still far from perfect (due to the API's design).  

##### `Command` Structure

| Property       | Type              | Description                                                | Example                                        |
|----------------|-------------------|------------------------------------------------------------|------------------------------------------------|
| `name`         | `Literal[string]` | Fully typed command name. Always lowercase.                | `":ban Player"` = `"ban"`                      |
| `full_content` | `string`          | Original unmodified command string.                        | `":ban Player for griefing"`                   |
| `targets?`     | `CommandTarget[]` | List of targeted players. Only in supported commands.      | `":kick P1,P2"` = [`"P1"`, `"P2"`]             |
| `args?`        | `CommandArg[]`    | Command arguments. Parsing depends on the command.         | `":time 12"` = `12`                            |
| `text?`        | `string`          | Extra command text not parsed as target(s) or argument(s). | `":pm Player hello there!"` = `"hello there!"` |

##### `CommandTarget` Structure

| Property           | Type      | Description                                                       | Example                        |
|--------------------|-----------|-------------------------------------------------------------------|--------------------------------|
| `original`         | `string`  | Exact target text as inputted.                                    | `"Player1"`                    |
| `referenced_name?` | `string?` | Extracted player name, if any. May be a partial or full username. | `":ban Player1"` = `"Player1"` |
| `referenced_id?`   | `int?`    | Extracted player ID (supported commands only).                    | `":ban 42"` = `42`             |

`referenced_name` and `referenced_id` are mutually exclusive except when the target is the command author (parsing happens based on the command).  

**These examples may help clarify the terms used and how they are parsed:**  
1. `:kick Player` - `kick` is the *command name*, `Player` is the first and only *target*, no *arguments*, no *text*
2. `:kick Player was being rude` - `kick` is the *command name*, `Player` is the first and only *target*, no *arguments*, `was being rude` is the *text*
3. `:kick Player1,Player2,Player3` - `kick` is the *command name*, `[Player1, Player2, Player3]` are the 3 *targets*, no *arguments*, no *text*  
4. `:time 12` - `time` is the *command name*, no *targets*, `12` is the first and only *argument* (typed as an integer), no *text*
5. `:weather rain` - `weather` is the *command name*, no *targets*, `rain` is the first and only *argument* (typed as an enum; `Weather.RAIN`), no *text*
6. A bad command (those still make it through to logs!) `:weather hello hey hi` - `weather` is the *command name*, no *targets*, unfortunately `hello` will be the first and only *argument* (typed as a string), `hey hi` is the *text*.  

And to clarify command targets:  
1. `:kick Player` - `Player` is the *original* text and the *referenced name*, no *referenced ID*
2. `:kick 1` - `1` is the *original* text, no *referenced name*, `1` is also the *referenced ID*
3. `:heal me` or `:heal` - both target the command *author* (e.g. named `Player` with ID `1`), hence; `me` is in both cases the *original* text, `Player` is the *referenced name*, `1` is the *referenced ID*

#### Get Mod Call Logs

```python
async def logs.get_mod_calls() -> List[ModCallEntry]
```

#### Get Emergency Call Logs

```python
async def logs.get_emergency_calls() -> List[EmergencyCallEntry]
```

***

### Module: Remote Command Execution

> [!NOTE]  
> This module is relatively large; not all command methods are documented. New command are added regularly. If a command is missing support, use `commands.run`.

The `server.commands` module allows you to interact with the PRC ER:LC server remote command execution API.  
This module provides built-in methods to run most/all remote-supported commands with convenient argument typing.

###### Examples of built-in command methods.
```python
await server.commands.kick(targets=["all"]) # // ":kick all"
await server.commands.kick("all") # // ":kick all" - same as above, no need to specify parameter names
await server.commands.send_pm(targets=["player1", "player2"], text="Hello World!") # // ":pm player1,player2 Hello World!"
await server.commands.set_time(12) # // ":time 12"
await server.commands.set_weather(Weather.RAIN) # // ":weather rain"
```

##### Run a Command Safely
The module provides a method to run/execute any remote command, even when no built-in method exists (yet).

```python
async def commands.run(
    name: CommandName,
    *,
    targets: Optional[Union[Sequence[CommandTargetPlayerNameOrId], CommandTargetPlayerNameOrId]] = None,
    args: Optional[Sequence[Union[CommandArg, CommandTargetPlayerNameOrId]]] = None,
    text: Optional[str] = None,
)
```

##### Run a Raw Command

> [!CAUTION]
> The raw `command` string is sent **AS-IS** to the API **WITH NO** sanitization. Be wary of what you pass in. Consider using `commands.run` or other safer built-in methods instead.

```python
async def commands._raw(command: str)
```

***

## Discord Webhook Logs
The webhook message handler allows you to interact with PRC ER:LC's private server webhook messages. These webhook messages can be configured to be sent to a webhook URL. Currently, the only supported platform is [Discord](https://discord.com/).  

With [Discord's Developer platform](https://discord.dev/), you can either listen for webhook messages via websockets ([Discord Gateway](https://docs.discord.com/developers/events/gateway)) or by fetching via HTTP (Discord REST API) with the 2 most popular options being:
- querying the Discord webhook's target channel [message history](https://docs.discord.com/developers/resources/message#get-channel-messages), or
- [fetching the webhook message](https://docs.discord.com/developers/resources/webhook#get-webhook-message) if you somehow got the message ID.

###### Get started with the webhook handler.
```python
handler = client.webhooks
```

#### Parse Webhook Message

```python
@overload
async def handler.parse(
    *,
    embed: object,
) -> WebhookMessage
```
```python
@overload
async def handler.parse(
    *,
    title: str,
    description: str,
    footer: str,
) -> WebhookMessage
```

The message parser has 2 overloads so that you can either pass in the full `embed` (if using `discord.py` or similar packages) or the `title`, `description` and `footer` directly. The `embed` object must have the attributes `title`, `description` and `footer.text` (nested).  

The webhook handler has other helpful methods, notably:
- `Webhooks.safe_parse` - parse a message does without raising any exception
- `Webhooks.is_valid` - check whether any input data is valid webhook message data

***

## Webhook Event Types
The library includes payload types for ER:LC's [Event Webhook](https://apidocs.policeroleplay.community/for-developers/v2-api-reference/event-webhook) endpoint. This URL will receive real-time `POST` requests that contain a body pertaining to certain supported events from the in-game server.  

You can import all tested payloads as well as the `PUBLIC_KEY` from `prc.api_types.events`. The example below clarifies this:

```python
from prc.api_types.events import *

# verify body using public key
your_verification_function(..., PUBLIC_KEY)

# ... your logic verifies the request and sets `body`

body: Any = ...
payload: EventWebhookPayload = body

# you can access all payload properties
payload["server"]
payload["events"]

for event in payload["events"]:
    if event["event"] == "CustomCommand":
        event["data"]["argument"]  # fully type safe

        ...
```