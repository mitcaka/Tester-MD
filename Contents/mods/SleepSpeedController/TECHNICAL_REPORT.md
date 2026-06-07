# Technical Report

## Sleep Detection

The server uses `getOnlinePlayers()` and checks each connected `IsoPlayer` with `player:isAsleep()`. A player is only treated as a real sleeper when they are alive, not dead, and not moving.

The tracker key prefers `player:getOnlineID()`, then falls back to username or local player number. The table stores only primitive data, not Java object references.

Client code sends transition hints from `Events.OnPlayerUpdate` and `Events.OnSleepingTick`, but the server does not trust those hints. It always re-checks `player:isAsleep()` on the server before tracking a player as sleeping.

## Wake, Disconnect, And Death Cleanup

Wake cleanup is primarily polling-based: each safety check rebuilds the sleeper table from online players. If a tracked key is no longer present in `getOnlinePlayers()`, it is removed as disconnected or no longer online.

Death cleanup uses `Events.OnCharacterDeath` where available server-side. The deprecated `Events.OnPlayerDisconnect` hook is registered if present, but polling remains the reliable fallback for disconnect cleanup.

If a player is dead or moving while still flagged `isAsleep()`, the mod removes them from the tracker and calls `player:setAsleep(false)` plus `player:setAsleepTime(0.0)` when available.

## Fast-Forward Reset

The server reads:

- `getGameSpeed()`
- `getGameTime():getMultiplier()`
- `getGameTime():getTrueMultiplier()`
- `getGameTime():getServerMultiplier()`

If no validated sleepers remain and any of those values indicate fast-forward, the server restores normal speed with `setGameSpeed(1)` and `getGameTime():setMultiplier(Config.ForceNormalMultiplier)`.

After reset, the server broadcasts `SleepSpeedController / TimeReset`. Clients use that only to clear stale local sleep-clock UI for players who are no longer asleep.

## Recurring Safety Checks

The server runs two lightweight checks:

- `Events.EveryOneMinute`, controlled by `Config.SafetyCheckEveryMinutes`
- `Events.OnTick`, throttled to every 300 real-time ticks

Both checks only loop over connected players.

## Uncertain Areas Requiring In-Game Testing

The exact dedicated-server behavior of Project Zomboid's internal sleep fast-forward is partly Java-side. The reset calls are verified as exposed methods, but the stuck-state bug should still be tested in a live B42.19 dedicated server.

`SleepingEvent:wakeUp(...)` and `IsoGameCharacter:forceAwake()` are exposed by Java, but this mod intentionally avoids relying on them during normal cleanup because vanilla Lua does not use them for the common multiplayer sleep path.

The server-side disconnect event surface is not fully stable. The mod uses polling from `getOnlinePlayers()` as the reliable disconnect cleanup path.
