# Water Faded Technical Report

## 1. Original Mod Analysis

The legacy mod at `E:\Steam\steamapps\workshop\content\108600\2849467715` is `Water Goes Bad`.

The newest branch present is `mods/WaterGoesBad/42.14`. It targets B42.14, requires `StarlitLibrary`, and implements:

- A saved random expiration day after vanilla water shutoff.
- Server-side tracking of loaded `waterPiped` objects.
- Creation of B42 `FluidContainer` components for piped fixtures that lack them.
- Conversion of remaining fixture water to tainted water after expiration.
- Gradual reduction of expired fixture water.
- A craftable `TapFilter` item and recipe.
- Client context menu options to add/remove filters on plumbed fixtures.
- A timed wrench action for changing filters.
- A narrow `ISTakeWaterAction:transferFluid` hook so unfiltered plumbed taps connected to tainted external water act tainted.

Older/root files also included direct rain barrel and metal drum taint propagation patches. Those were absent from the B42.14 branch and are obsolete in B42.19 because vanilla rain barrels now serialize `taintedWater` and restore it through `FluidType.TaintedWater`.

## 2. Old Files Reviewed

Primary B42 branch:

- `42.14/mod.info`
- `42.14/media/sandbox-options.txt`
- `42.14/media/lua/shared/WaterGoesBad/Utils.lua`
- `42.14/media/lua/shared/WaterGoesBad/Registries.lua`
- `42.14/media/lua/shared/WaterGoesBad/ChangeTapFilterAction.lua`
- `42.14/media/lua/client/WaterGoesBad/ContextMenu.lua`
- `42.14/media/lua/server/WaterGoesBad/ExpirationManager.lua`
- `42.14/media/lua/server/WaterGoesBad/WaterObjectManager.lua`
- `42.14/media/lua/server/WaterGoesBad/hooks.lua`
- `42.14/media/scripts/WaterGoesBad/items.txt`
- `42.14/media/scripts/WaterGoesBad/recipes.txt`

Older/root comparison:

- `media/lua/server/WaterGoesBad/RainBarrels.lua`
- `media/lua/server/WaterGoesBad/Filters.lua`
- `media/lua/server/WaterGoesBad/ClientCommands.lua`
- `media/lua/client/WaterGoesBad/TimedActions.lua`
- root item, recipe, sandbox, and translation files

## 3. Old APIs Found

The old implementation used:

- `Events.OnInitGlobalModData`
- `Events.EveryHours`
- `Events.OnLoadedTileDefinitions`
- `Events.OnFillWorldObjectContextMenu`
- `Events.OnClientCommand`
- `ISTimedActionQueue`
- `ISBaseTimedAction`
- `ISTakeWaterAction:transferFluid`
- `IsoObject:getUsesExternalWaterSource()`
- `IsoObject:FindExternalWaterSource()`
- `IsoFlagType.waterPiped`
- `ComponentType.FluidContainer`
- `GameEntityFactory.AddComponent`
- `Fluid.Water` and `FluidType.TaintedWater`
- `object:getModData()`
- `object:transmitModData()`
- `object:sync()`
- Starlit `LuaEvent`, `EntityHandle`, and `TaskManager`

## 4. B42.19 Replacements Used

Water Faded checked current B42.19 game files and uses:

- `GameEntityFactory.AddComponent(object, true, component)` with fallback for older signatures.
- `FluidType.Water` and `FluidType.TaintedWater`.
- `object:emptyFluid()`, `object:addFluid()`, `object:getFluidAmount()`, and `object:getFluidContainer()`.
- Current fixture sprite property keys `waterAmount` and `waterMaxAmount`.
- `ISTakeWaterAction:transferFluid` as the current water transfer point.
- `Events.OnClientCommand` and `sendClientCommand(player, module, command, args)` for MP authority.
- `Events.OnFillWorldObjectContextMenu` for client-only menu additions.
- `MapObjects.OnLoadWithSprite` for event-driven loaded object tracking.
- `Events.EveryOneMinute` for bounded processing batches.

The Starlit dependency was removed and replaced with local, namespaced helpers.

## 5. Feature Parity

Fixture water expiration:

- Old behavior: After vanilla water shutoff plus a random configured delay, remaining piped fixture water goes bad.
- Water Faded: Preserved. The server stores `ModData.WaterFaded.expirationDay`.
- Status: Preserved and namespaced.

Fixture tainting:

- Old behavior: Loaded water-piped fixtures are tainted after expiration.
- Water Faded: Preserved using B42.19 `emptyFluid()` plus `addFluid(FluidType.TaintedWater, amount)`.
- Status: Preserved and modernized.

Fixture drainage:

- Old behavior: Expired fixture water drains over time with a minimum remaining amount.
- Water Faded: Preserved with hourly scheduling and bounded per-minute object batches.
- Status: Preserved and dependency-free.

Tap filter item:

- Old behavior: Adds a craftable tap filter.
- Water Faded: Preserved as `WaterFaded.TapFilter`.
- Status: Preserved with new namespace and icon. Rebalanced so installed filters now have finite clean-water capacity instead of lasting forever.

Tap filter recipe:

- Old behavior: Craft with sharp tool, empty bottle, charcoal, ripped sheet, and tape.
- Water Faded: Preserved with `WaterFaded` output and higher material cost.
- Status: Preserved and rebalanced.

Add/remove filter menu:

- Old behavior: Client right-click menu on plumbed fixtures.
- Water Faded: Preserved client-side only. Server validates final result.
- Status: Preserved and made MP-authoritative.

Timed action:

- Old behavior: Wrench timed action changes object modData and inventory.
- Water Faded: The client action only animates and requests completion in MP. SP applies through the shared path.
- Status: Preserved and hardened.

Plumbed tainted water:

- Old behavior: Unfiltered taps connected to tainted external water should provide tainted water. Filtered taps should use vanilla clean behavior.
- Water Faded: Preserved through a narrow `ISTakeWaterAction:transferFluid` wrapper.
- Status: Preserved with documented monkey patch.

Rain barrel patch:

- Old behavior: Older branch patched rain barrel and metal drum global objects to preserve tainted state.
- Water Faded: Not recreated. B42.19 vanilla already persists rain barrel tainted state with fluid containers.
- Status: Removed as obsolete.

## 6. Multiplayer Authority Model

Clients can:

- Add context menu options.
- Show tooltips.
- Equip a pipe wrench.
- Run the local timed action.
- Send `WaterFaded / RequestChangeTapFilter` at completion.

The server validates:

- Command module and command name.
- Player exists.
- Square and object index exist.
- Optional sprite name still matches.
- Object is water-piped and uses an external water source.
- Player is within `MaxActionDistance`.
- Desired filter state is still valid.
- Player has an unbroken pipe wrench.
- Player has a tap filter when adding one.
- Player has inventory room when removing one.

The server applies:

- Inventory item removal/addition.
- `object:getModData().WaterFaded.hasTapFilter`.
- `object:transmitModData()`.
- Object sync where available.

## 7. Client/Server Command Flow

1. Client right-clicks a plumbed water fixture.
2. Client displays add/remove filter if the fixture is eligible.
3. Client equips an unbroken pipe wrench.
4. Client runs `WaterFadedChangeTapFilterAction`.
5. On completion in MP, the client sends:

```lua
sendClientCommand(player, "WaterFaded", "RequestChangeTapFilter", args)
```

6. Server receives it through `Events.OnClientCommand`.
7. Server re-finds and re-validates the object.
8. Server applies or rejects the change.

## 8. Save/ModData Handling

Global data:

- New key: `ModData.getOrCreate("WaterFaded").expirationDay`
- Optional migration: copies `ModData.get("WaterGoesBad").expirationDay` when present and when Water Faded has no saved expiration day.

Object data:

- New key: `object:getModData().WaterFaded`
- `hasTapFilter`: tap filter state.
- `lastUpdateHours`: last simulated expiration/drainage hour.
- `lastFilterChangeHours`: informational timestamp.

Optional object migration copies:

- `object:getModData().WaterGoesBad.hasTapFilter`
- `object:getModData().WaterGoesBad.lastUpdateHours`
- old root `object:getModData().hasFilter`

Migration never deletes old data.

## 9. Compatibility Risks

The only monkey patch is `ISTakeWaterAction:transferFluid`. It is scoped to unfiltered fixtures that use an external water source whose source is tainted. The original function is restored around the redirected transfer.

Object lookup by square and object index can become invalid if the object is removed or another mod changes the square. The server rejects invalid requests and drops unloaded records during processing.

The mod intentionally does not alter vanilla wells, natural water, rain collector persistence, farming, or normal item drinking.

## 10. Testing Results Or Required Manual Tests

Static review was completed against local B42.19 Lua files. In-game testing still needs to be performed with the checklist in `TESTING_CHECKLIST.md`.

No automated Project Zomboid runtime test was run from Codex.
