# Water Faded Testing Checklist

## Launch

- [ ] Launch single-player with only `Water Faded` enabled.
- [ ] Confirm no startup errors in `console.txt`.
- [ ] Launch a dedicated server with only `Water Faded` enabled.
- [ ] Connect as a normal client.
- [ ] Confirm no dedicated server startup errors.

## Fixture Expiration

- [ ] Set vanilla water shutoff to immediate or a short delay.
- [ ] Set `WaterFaded.ExpirationMin = 0` and `WaterFaded.ExpirationMax = 0`.
- [ ] Load a house with sinks, toilets, and bathtubs.
- [ ] Confirm loaded piped fixtures get finite B42 fluid containers.
- [ ] Advance time and confirm fixture water becomes tainted after expiration.
- [ ] Confirm fixture water amount drains when `WaterReductionRate > 0`.
- [ ] Confirm fixture water does not drain below `MinimumWaterLeft`.
- [ ] Set `WaterReductionRate = 0` and confirm water amount does not drain.

## Context Menus

- [ ] Right-click a normal unplumbed fixture and confirm no tap filter option appears.
- [ ] Right-click a plumbed fixture connected to an external water source and confirm add/remove filter appears.
- [ ] Test the add filter option with a pipe wrench and tap filter.
- [ ] Test the add filter option with no pipe wrench.
- [ ] Test the add filter option with no tap filter.
- [ ] Test the remove filter option with a pipe wrench.
- [ ] Test the remove filter option with a full inventory.
- [ ] Remove a partially used filter and confirm the returned item keeps its remaining capacity when reinstalled.
- [ ] Confirm tainted tooltip text appears when external water is tainted and no filter is installed.
- [ ] Confirm tainted tooltip text is not added when the tap has a filter.

## Multiplayer Authority

- [ ] Client attempts to add a filter while too far away.
- [ ] Client starts action near the tap, walks away before completion, and the server rejects it.
- [ ] Client starts action with the tap filter, then drops the tap filter before completion, and the server rejects it.
- [ ] Client starts remove action, another player removes the filter first, and the server rejects the stale request.
- [ ] Two players interact with the same fixture at the same time.
- [ ] Client disconnects during the timed action.
- [ ] Reconnect and confirm inventory and fixture modData are consistent.

## Water Behavior

- [ ] Fill a common water bottle from expired fixture water and confirm it is tainted.
- [ ] Drink directly from expired fixture water and confirm tainted water behavior.
- [ ] Fill from a plumbed fixture connected to a tainted rain collector with no filter and confirm the taken water is tainted.
- [ ] Add a filter to that plumbed fixture and confirm the taken water is clean.
- [ ] Keep drawing from the filtered tainted source until the filter is consumed and confirm the fixture stops filtering.
- [ ] Remove the filter and confirm the water becomes tainted again.
- [ ] Test with a rain collector and confirm vanilla rain collector taint persistence is not broken.
- [ ] Test with sinks, toilets, and bathtubs.
- [ ] Test with wells or natural water and confirm Water Faded does not change them.
- [ ] Test farming/watering cans if water is taken from affected fixtures.

## Persistence And Migration

- [ ] Save and reload after filters are installed.
- [ ] Confirm `object:getModData().WaterFaded.hasTapFilter` persists.
- [ ] Save and reload after fixture water has expired and drained.
- [ ] Confirm expiration day is stable across restarts.
- [ ] Enable migration on a save with old `WaterGoesBad` data and confirm data is copied, not deleted.
- [ ] Disable migration and confirm old data is not copied.

## Logging

- [ ] Run with `Debug = false` and confirm no debug spam.
- [ ] Run with `Debug = true` and confirm useful diagnostics appear.
- [ ] Confirm rejected MP actions log a concise warning only once per rejection.
