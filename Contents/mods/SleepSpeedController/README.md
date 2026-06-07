# Sleep Speed Controller

Sleep Speed Controller is a Project Zomboid Build 42.19 multiplayer safety mod for dedicated servers. It watches sleeping players server-side and resets time speed when no connected player is genuinely sleeping anymore.

The mod does not replace vanilla sleep. It only guards against stuck sleep fast-forward states where the sleep/clock icon remains visible, players can move after waking, and the server keeps running at accelerated time.

## Install

Copy the `SleepSpeedController` folder into your Zomboid mods folder or package it for Workshop upload.

For Build 42 server configs, use the mod ID:

```ini
Mods=\SleepSpeedController
```

This repository includes both the requested root layout and a matching `42/` layout. If your loader prefers version-specific B42 mods, use the `SleepSpeedController/42` contents as the active mod folder.

## Configuration

Edit `media/lua/shared/SleepSpeedController_Shared.lua`:

```lua
SleepSpeedController.Config = {
    Debug = false,
    SafetyCheckEveryMinutes = 1,
    ForceNormalMultiplier = 1.0,
    ResetOnlyWhenNoSleepers = true
}
```

Set `Debug = true` to print transition and safety-check details. With `Debug = false`, the mod stays quiet except for actual repairs and startup.

## How It Works

The server keeps `SleepSpeedController.sleepingPlayers`, keyed by online ID when available. It refreshes that table from `getOnlinePlayers()` and validates each player with `player:isAsleep()`, `player:isDead()`, `player:isAlive()`, and `player:isPlayerMoving()`.

If nobody is actually sleeping and time is faster than normal, the server calls:

```lua
setGameSpeed(1)
getGameTime():setMultiplier(1.0)
```

Clients only send sleep-state hints and clear stale local sleep UI after the server announces a reset. The authoritative correction happens in `media/lua/server/SleepSpeedController_Server.lua`.

## Logs

Look for lines beginning with:

```text
[SleepSpeedController]
```

Useful messages include:

- `Server controller loaded`
- `Tracking sleeper ...`
- `Removing sleeper ...`
- `Cleared invalid asleep flag ...`
- `Reset time speed to normal ...`

Enable `Debug = true` for transition-level logging.

## Verified B42.19 API Surface

Checked against the installed game at `E:\Steam\steamapps\common\ProjectZomboid`:

- `IsoGameCharacter:isAsleep()`
- `IsoGameCharacter:setAsleep(boolean)`
- `IsoGameCharacter:forceAwake()`
- `IsoGameCharacter:isDead()`
- `IsoGameCharacter:isAlive()`
- `IsoGameCharacter:isPlayerMoving()`
- `IsoPlayer:getOnlineID()`
- `IsoPlayer:getUsername()`
- `getOnlinePlayers()`
- `getPlayerByOnlineID(id)`
- `getGameSpeed()`
- `setGameSpeed(int)`
- `getGameTime()`
- `GameTime:getMultiplier()`
- `GameTime:getTrueMultiplier()`
- `GameTime:getServerMultiplier()`
- `GameTime:setMultiplier(float)`
- `sendClientCommand(...)`
- `sendServerCommand(...)`
- `Events.EveryOneMinute`
- `Events.OnTick`
- `Events.OnClientCommand`
- `Events.OnServerCommand`
- `Events.OnCharacterDeath`
- `Events.OnSleepingTick`

Vanilla Lua references used include `ISSleepDialog.lua`, `ISSleepingUI.lua`, `ISWorldObjectContextMenu.lua`, `SpeedControlsHandler.lua`, and `server/ClientCommands.lua`.
