# MVP 3 — Local Zigbee Migration

## Purpose

Restore Home Assistant's access to the devices behind the two SmartThings hubs, without depending on the internet or a vendor API. SmartThings requires a paid API plan from 2026-12-15, and that plan does not appear to be available in Sweden.

## Scope

* A local Zigbee network run by Home Assistant, using a SONOFF Dongle Max (Dongle-M) and Zigbee2MQTT.
* Four existing Zigbee devices moved from SmartThings: bathroom fan outlet, living room outlet, living room climate sensor, and basement smoke detector.
* Two Aeotec MultiSensor 6 units (Z-Wave Plus) moved to the existing TellStick ZNet Lite v2: food cellar and bedroom. They still reach Home Assistant through Telldus' cloud.
* Automations, scenes, and dashboards updated to match.

## Acceptance Criteria

- [ ] The four Zigbee devices report to and, where applicable, are controlled from Home Assistant through Zigbee2MQTT.
- [ ] The laundry room ventilation automation starts and stops the fan, verified by trace and by the physical fan.
- [ ] Food cellar lighting turns on with motion and off one minute after motion ends.
- [ ] The evening lighting scenes control the living room outlet and no longer reference a missing entity.
- [ ] A smoke detector self-test is visible in Home Assistant.
- [ ] Bedroom and food cellar temperature and humidity are shown on the dashboards.
- [ ] The migrated Zigbee devices still work in Home Assistant with the internet connection disconnected.
- [ ] No Zigbee network key or other secret is tracked by Git.

## Status

In progress. Devices moved 2026-12-14; deployment and verification remain. See `docs/plans/003-local-zigbee-migration.plan.md`.

## Out of Scope

* Samsung fridge and freezer. They connect directly to Samsung's cloud and remain unavailable for now.
* A Z-Wave radio.
* Cloud dependency in other integrations. The food cellar light and several other lights are Verisure outlets, so they still need the internet.
