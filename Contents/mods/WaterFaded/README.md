# Water Faded

Water Faded is a clean-room Project Zomboid Build 42.19 rebuild of the legacy workshop mod `Water Goes Bad` from workshop item `2849467715`.

The rebuild was made with permission to use the dated mod for reference, behavior research, compatibility understanding, and feature parity. It does not require the original workshop mod and does not reuse the old namespace.

## What It Does

After the vanilla water shutoff, water left in loaded water-piped fixtures eventually becomes tainted. Once expired, the remaining fixture water also drains down over time, leaving a configurable minimum amount.

Players can craft a tap filter and install it on plumbed fixtures that draw from an external water source. If the external source is tainted, an unfiltered tap behaves as tainted while a filtered tap can provide clean water through the current B42 water-taking action.

## Multiplayer

Water Faded is server-authoritative for gameplay state.

Clients may show context menus and run the wrench timed action. On completion they send a `WaterFaded` client command to the server. The server validates the player, distance, target object, required pipe wrench, required tap filter, current filter state, and inventory room before it changes object modData or inventory.

Fixture expiration, tainting, drainage, and object synchronization run on the server or in local single-player.

## Single-Player

Single-player uses the same shared validation and apply path, but without network commands. The timed action applies locally after it completes.

## Install

Place the `WaterFaded` folder in your Project Zomboid `mods` folder, then enable `Water Faded` in the Mods menu.

## Dedicated Server Install

Add the mod id to the server mod list:

```text
Mods=WaterFaded
```

If using Workshop upload tooling later, add the corresponding workshop id after publishing. No dependency on `WaterGoesBad` or `StarlitLibrary` is required.

## Config Options

`Debug`: Prints extra diagnostics when enabled. Warnings always print.

`ExpirationMin`: Earliest day after vanilla water shutoff when fixture water can expire.

`ExpirationMax`: Latest day after vanilla water shutoff when fixture water can expire.

`NeedFilterWater`: Enables tap filter behavior for plumbed external water sources.

`WaterReductionRate`: Fractional drainage rate for expired fixture water. `0` disables drainage, `1` drains immediately to the minimum.

`MinimumWaterLeft`: Fraction of fixture capacity that remains after drainage.

`TapSizeScalar`: Multiplies fixture capacity when Water Faded creates B42 fluid containers for piped fixtures.

`FilterMaxUnits`: How much tainted external water one installed tap filter can clean before it is used up.

`EnableSaveMigration`: Copies recognized legacy `WaterGoesBad` object/global data into `WaterFaded` keys without deleting the original keys.

## Known Limitations

The mod does not scan the whole map. It tracks loaded water-piped objects via `MapObjects.OnLoadWithSprite`.

Water Faded intentionally does not patch vanilla rain collector global objects. Build 42.19 already preserves rain collector tainted state through the fluid container system.

The `ISTakeWaterAction` hook is narrow but still a monkey patch. It only redirects transfer from an unfiltered plumbed fixture when the external source is tainted.

## Testing Checklist

See `TESTING_CHECKLIST.md` for the full manual test list.

## Files Created

- `mod.info`
- `poster.png`
- `icon.png`
- `README.md`
- `TECHNICAL_REPORT.md`
- `TESTING_CHECKLIST.md`
- `media/sandbox-options.txt`
- `media/lua/shared/WaterFaded_Config.lua`
- `media/lua/shared/WaterFaded_Shared.lua`
- `media/lua/client/WaterFaded_Client.lua`
- `media/lua/server/WaterFaded_Server.lua`
- `media/scripts/WaterFaded_Items.txt`
- `media/scripts/WaterFaded_Recipes.txt`
- `media/ui/WaterFaded_Icon.png`
- `media/textures/Item_WaterFaded_TapFilter.png`
- English translation files under `media/lua/shared/Translate/EN`
