# Roadmap — Home Assistant

This roadmap tracks the direction of ongoing work on this Home Assistant configuration repository. It's a living document — update it as priorities shift or firm up, rather than leaving it to go stale.

## Done — Repository Foundation

MVP 1 is complete: `docs/mvp/001-project-foundation.md`.

## Now — Local Zigbee Migration

MVP 3: the SmartThings devices run locally on Zigbee2MQTT and Telldus. Runtime verification and close-out remain; see `docs/plans/003-local-zigbee-migration.plan.md`.

## Next — Dashboard Redesign

MVP 4 replaces the current dashboards with a calm, exception-based set: Hem, Säkerhet, Klimat, Energi, Rum, and Teknik. The reasoning is in `docs/dashboards/` and the work in `docs/plans/004-dashboard-redesign.plan.md`. It also replaces the earlier plans for the Energy and Cleaning & Automation dashboards, and retires the floor plan (MVP 2, cancelled).

## Later — Energy Data

Solar, battery, and whole-house consumption require a Sigenergy upgrade, planned after Christmas 2026, and its integration. Until then the Energi dashboard uses the Nord Pool spot price.

## Beyond That

Not yet defined. The project is expected to grow to include more applications and shared packages over time, but concrete scope for that is currently unknown and shouldn't be assumed or invented here. Add to this roadmap as real decisions are made, not as speculation.
