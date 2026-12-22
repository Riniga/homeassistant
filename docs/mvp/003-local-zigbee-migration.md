# MVP 3 — Local Zigbee Migration

## Purpose

Restore Home Assistant's access to the devices behind the two SmartThings hubs, without depending on the internet or a vendor API. SmartThings requires a paid API plan from 2026-12-15, and that plan does not appear to be available in Sweden.

## Scope

* A local Zigbee network run by Home Assistant, using a SONOFF Dongle Max (Dongle-M) and Zigbee2MQTT. A ConBee II was used from 2026-12-14 to 2026-12-19 until the Dongle Max arrived.
* Four existing Zigbee devices moved from SmartThings: bathroom fan outlet, living room outlet, living room climate sensor, and basement smoke detector.
* Two Aeotec MultiSensor 6 units (Z-Wave Plus) moved to the existing TellStick ZNet Lite v2: food cellar and bedroom. They still reach Home Assistant through Telldus' cloud.
* Automations, scenes, and dashboards updated to match.

## Acceptance Criteria

- [x] The four Zigbee devices report to and, where applicable, are controlled from Home Assistant through Zigbee2MQTT. Verified 2026-12-22 by Rickard.
- [x] The laundry room ventilation automation starts and stops the fan, verified by trace and by the physical fan. Verified 2026-12-22 by Rickard, by automation and manually.
- [x] Food cellar lighting turns on with motion and off one minute after motion ends. Verified 2026-12-22 by Rickard; the light turns on about 2 seconds after motion, as it did before the migration.
- [x] The evening lighting scenes control the living room outlet and no longer reference a missing entity. Verified 2026-12-22 by Rickard, evening and morning.
- [x] A smoke detector self-test is visible in Home Assistant. Verified 2026-12-19: the self-test triggered the test notification.
- [x] Bedroom and food cellar temperature and humidity are shown on the dashboards. Verified 2026-12-22 by Rickard.
- [x] The migrated Zigbee devices still work in Home Assistant with the internet connection disconnected. Verified 2026-12-22 by Rickard: Zigbee2MQTT, MQTT, and the Zigbee devices worked locally without internet.
- [x] No Zigbee network key or other secret is tracked by Git. Verified 2026-12-22: `zigbee2mqtt/` is ignored and no file from it is tracked.

## Status

Complete 2026-12-22. Devices moved 2026-12-14, deployed, and switched to the Dongle Max 2026-12-19. All acceptance criteria are verified, and all devices returned after a Home Assistant restart. A local Telldus solution is left as a follow-up; see `docs/plans/003-local-zigbee-migration.plan.md`.

## Out of Scope

* Samsung fridge and freezer. They connect directly to Samsung's cloud and remain unavailable for now.
* A Z-Wave radio.
* Cloud dependency in other integrations. The food cellar light and several other lights are Verisure outlets, so they still need the internet.
