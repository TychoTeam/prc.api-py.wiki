> [!NOTE]
> Throughout this documentation, we may use question marks to mark fields as `optional?`.

> [!WARNING]
> You should initialize **ONLY ONE** client per project. Some features may **NOT** function otherwise. Preferably, use a shared file across the project.

###### Get started with the main client.
```python
from prc import PRC

client = PRC()
```

| **Parameter**         | **Type** | **Description**                                                                                                                   | **Default**                               |
|-----------------------|----------|-----------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|
| `global_key?`         | `string` | PRC API global authorization key, if approved ([apply](https://apidocs.policeroleplay.community/for-developers/access-requests)). |                                           |
| `default_server_key?` | `string` | Set a default client-wide private server key to use for the private server handler.                                               |                                           |
| `base_url?`           | `string` | The base URL used across the client for requests to the PRC API.                                                                  | `https://api.policeroleplay.community/v1` |

***
## Game Statistics
The PRC public game statistics endpoint can be used to retrieve live details about ER:LC. This endpoint is not documented, use at your own risk.

```python
async def client.get_stats() -> (GameStatistics | None)
```
## Reset Global Key
The client exposes a method that uses the documented PRC global authorization key reset endpoint.

```python
async def client.reset_key() -> None
```

After resetting the global authorization key, **all cache will be reset** and the key will be saved to the client.

## Private Servers
The private server handler allows you to interact with PRC [ER:LC private server HTTP APIs](https://apidocs.policeroleplay.community/for-developers/api-reference).

###### Get started with the server handler using a server key.
```python
server = client.get_server()
```

| **Parameter**        | **Type**  | **Description**                                                                             | **Default**            |
|----------------------|-----------|---------------------------------------------------------------------------------------------|------------------------|
| `server_key?`        | `string`  | Your server API key ([retrieve](https://apidocs.policeroleplay.community/#authentication)). | `[default_server_key]` |
| `ignore_global_key?` | `boolean` | Whether to avoid using the global authorization key provided on client initialization.      | `False`                |

By default, all methods in the server handler are cached for `3` seconds. Since most data returned by the API is *not* live data and is usually cached for some durations, this is the approach we recommended going with.  

As the package is designed around a single shared client, the server handler's cached data can and is synced across the client. The example below clarifies this.

```python
async def one():
  server = client.get_server("xxx") # MUST be the same private server, even if the key was regenerated.
  status = await server.get_status()
  print(server.name) # same as status.name // "My Server"

# ... one()

async def two():
  server = client.get_server("xxx")
  print(server.name) # // "My Server"

# ... two()
```

This will work as long as the same main client is shared, even across different files.  

The server handler can identify and recognize which server each key belongs to, hence even after regenerating a key (via game server settings), the handler will still retrieve the synced data properly.

***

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
async def server.get_players() -> List[ServerPlayer]
```

#### Get Server Join Queue

> [!TIP]
> After fetching server the join queue, `Server.queue_count` will be updated.

```python
async def server.get_queue() -> List[QueuedPlayer]
```

#### Get Server Bans

> [!WARNING]
> Unfortunately, the API does not support pagination. Bans may include **thousands** of entries. While it makes things easier it can use up bandwidth pretty fast (a popular, heavily moderated private server with >15,000 bans can reach 300+ KBs per request).

```python
async def server.get_bans() -> List[Player]
```

#### Get Server Spawned Vehicles

> [!TIP]
> After fetching server vehicles and players (separately), `ServerPlayer.vehicle` will be accessible.

```python
async def server.get_vehicles() -> List[Vehicle]
```

Vehicles in the API are a nightmare to work with. Thankfully, we spent some time and gathered a list of all vehicle names and models and put it in 2 extremely useful string literals. This adds support for [IntelliSense](https://code.visualstudio.com/docs/editing/intellisense). We have also implemented a parser that handles most edge-cases to make this list as accurate as possible.  

<img width="766" height="333" alt="image" src="https://github.com/user-attachments/assets/1835fb42-d279-4230-9cc6-ad583aacd175" />

A private server can have up to `max_players * 2` vehicles. Every player can have 2 vehicles; 1 primary, 1 secondary.  

**Terminology**
- The *full name* is the vehicle's unique release name (e.g. `1977 Arrow Phoenix Nationals`).
- The *model* is the vehicle's *possibly shared* model name, models *may* have multiple releases (e.g. `Arrow Phoenix Nationals`).
- The *year* is the vehicle's "real" release year, it differentiates between a model's different releases (e.g. `1977`).
- A *primary* vehicle includes all vehicles in the game except *secondary* vehicles.
- A *secondary* vehicle is a vehicle that can be spawned alongside the *primary* vehicle, it includes ATVs, UTVs, the lawn mower and such.  

All vehicles will always have both a full name and a model. Some may not contain a year, meaning both the full name and the model will be equal.  
Vehicles are not unique in a private server. Vehicles are only unique to the vehicle owner.  

**The vehicles class can be used to:**  
1. check for specific vehicles - `vehicle.full_name == "2025 Pea Car"`
2. check for vehicle models - `vehicle.model == "Chevlon Camion PPV"` (matches all 3+ releases; 2000, 2008, etc.)
3. check for prestige (aka. exotic) vehicles - `vehicle.is_prestige() # True/False`.

#### Get All Server Staff

> [!WARNING]
> This method uses an endpoint that is marked as **deprecated**. Use at your own risk.

> [!TIP]
> After fetching server staff, `Server.total_staff_count` will be updated to the total count of unique staff (excluding owner).

```python
async def server.get_staff() -> ServerStaff
```

The player lists used in the different permission levels are not unique. A player may be a moderator, administrator and even a co-owner - all at the same time. The package does not change how the API does this, but we added a handy `count()` method to quickly count all unique staff.  

***

### Module: Server Logs
The `server.logs` module allows you to retrieve various logs from the server.

#### Get Access (Join/Leave) Logs

> [!TIP]
> After fetching server access logs and players (separately), you can access the latest join date for a player at `ServerPlayer.joined_at`. The example below clarifies this.
> ```python
> players = await server.get_players()
> await server.logs.get_access() # you can even get joins AFTER players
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

Commands are a very advanced topic, probably the most. This is mostly due to how user input can be very random and not much sanitization is done by the game, hence parsing it perfectly is very challenging. `CommandEntry`s tries to do exactly that.  
Each command log entry contains an author, entry logging date/time, and a `Command`.  

A `Command` contains the following:  
 1. `name`: fully typed (string literal) command name, always lowercase (e.g. `:ban Player`, command name is `ban`)
 2. a list of `targets?`: all players that were targeted by the command (e.g. `:ban Player`, `Player` is the target; `:kick Player1,Player2`, `Player1` and `Player2` are the 2 targets), targets use a helpful `CommandTarget` class
 3. a list of `args?`: arguments used in the command; can be a `CommandTarget` (only in `:tp`), a `Weather` enum (only in `:weather`), a `FireType` enum (only in fire-related commands), a 1-word string (mostly for invalid input since no command accepts a string argument, e.g. `:weather SUNSHINE`, argument is `SUNSHINE`), or an integer (e.g. `:time 12`, argument is `12`)
 4. `full_content`: the original unmodified command string (e.g. `:ban Player and whatever text the command contained`)
 5. `text?`: any text used in the command that is not a target or an argument (e.g. `:pm Player this is a message!`, `this is a message!` is the command text).  

A `CommandTarget` is a useful class with some helpful utilities.  
It most importantly contains the following:  
 - `original`: the exact target as mentioned in the command (e.g. `:ban Player`, `original` is `Player`), it is separated into;
 - `referenced_name?`: the referenced player name (e.g. `Player`), if any
 - `referenced_id?`: this is only set in supported commands (`ban`, `mod` and a few others), it is the referenced player ID (in this case `None`, but in `:ban 1` the ID would be `1` and no referenced name is set).  
They may both be set together if the target is the command author (supported commands only).  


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

***

### Module: Remote Command Execution

> [!NOTE]  
> This module is relatively large; not all command methods are documented.

The `server.commands` module allows you to interact with the PRC ER:LC server remote command execution API.  
This module provides built-in methods to run most/all remote-supported commands with convenient argument typing.

###### Examples of built-in command methods.
```python
await server.commands.kick(targets=["all"]) # // ":kick all"
await server.commands.kick(["all"]) # // ":kick all" - same as above, no need to specify parameter names
await server.commands.send_pm(targets=["player1", "player2"], text="Hello World!") # // ":pm player1,player2 Hello World!"
await server.commands.set_time(12) # // ":time 12"
await server.commands.set_weather(Weather.RAIN) # // ":weather rain"
```

##### Run a Command Safely
The module provides a method to run/execute any remote command, even when no built-in method exists (yet).

```python
async def commands.run(
    name: CommandName,
    targets: Optional[List[CommandTargetPlayer]] = None,
    args: Optional[List[CommandArg]] = None,
    text: Optional[str] = None,
)
```

##### Run a Raw Command

> [!CAUTION]
> The raw `command` string is sent **AS-IS** to the API **WITH NO** sanitization. Be wary of what you pass in. Consider using `commands.run` or other safer built-in methods instead.

```python
async def commands._raw(command: str)
```