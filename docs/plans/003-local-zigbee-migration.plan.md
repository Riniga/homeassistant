# Plan 003 — Local Zigbee Migration

## Goal

Implement MVP 3 (`docs/mvp/003-local-zigbee-migration.md`): move the Zigbee devices behind the SmartThings hubs to a local Zigbee network, and replace the two Z-Wave multisensors with Zigbee sensors.

This work is not on the current roadmap. It is forced by an external deadline, 2026-12-15, and takes priority over the Energy dashboard.

## Status

**Complete 2026-12-22.** Deployed and switched to the Dongle Max 2026-12-19; runtime verification finished 2026-12-22. The phases below were planned around the Dongle Max and were brought forward. What differs from them:

* **Coordinator:** an existing ConBee II ran Zigbee2MQTT from 2026-12-14. On 2026-12-19 it was replaced by the Dongle Max over USB (`ember` adapter, EmberZNet 7.4.5). Zigbee2MQTT formed a new network with the same channel and PAN ID, cleared its device list, and removed the devices from Home Assistant. All four devices were paired again. The switch and update entities got their old IDs back automatically; four sensor entities came back with English suffixes and were renamed by hand. The ConBee II is kept as a fallback, with the old Zigbee2MQTT configuration saved on the Pi. LQI after the switch: smoke detector 144, living room outlet 144, climate sensor 136, fan outlet 76.
* **Zigbee devices:** all four are paired, including the smoke detector, which was moved earlier than phase 4 planned.
* **Multisensors:** the Aeotec units were kept and paired with the existing TellStick ZNet Lite v2 over Z-Wave, instead of being replaced. The Home Assistant integration polls once a minute, so food cellar motion can be delayed. Tamper and battery values are not available.
* **Food cellar light:** moved from the Verisure outlet to the 433 MHz outlet `switch.matkallare_outlet_ledbelysning_telldus`, which gives no feedback on its real state.
* **Smoke alert:** a new automation notifies two phones. It is an ordinary notification and may be silenced by Do Not Disturb. A second automation notifies the same phones when the detector's self-test runs, so each self-test checks the whole chain from detector to phone.

Remaining:

- [x] Deploy.
- [x] Run the verification steps of phases 2 to 5 on the Dongle Max: fan by automation, food cellar light, evening scenes, and control of both outlets. Verified 2026-12-22 by Rickard. The food cellar light turns on about 2 seconds after motion, as before; a faster local solution can come with the Telldus item below.
- [x] Test the smoke notification. Verified 2026-12-19 with the self-test and the automation "Test Rök i källarhallen".
- [x] Switch to the Dongle Max.
- [ ] Consider Telldus' local API, and a local Telldus event for the food cellar light. Not required for MVP 3; kept as a follow-up.
- [x] Phase 6. Done 2026-12-22. Its SmartThings decision is done; the dashboard rows it mentions are replaced by MVP 4.

The phase checklists below record the original plan. They were carried out in a different order and are not ticked individually; this list is what remains.

## Assumptions

* **Coordinator:** SONOFF Dongle Max (Dongle-M), ordered 2026-12-13. Connected by USB first; Ethernet is the fallback if range is poor. Not Wi-Fi, which Zigbee2MQTT advises against.
* **Host:** Raspberry Pi 4.
* **Software:** Zigbee2MQTT rather than the built-in ZHA. This departs from the "prefer native" rule because the smoke detector is listed as supported by Zigbee2MQTT, while one third-party guide reports it as broken in ZHA. The Mosquitto broker app is already installed, but the registry export shows no MQTT entities, so the MQTT integration may need to be set up.
* **Existing `zigbee.db`:** left from an earlier ZHA network. Zigbee2MQTT does not use it. Leave it in place.
* Devices are moved one at a time. A device can only belong to one Zigbee network, so it leaves the SmartThings app when it moves.
* Registry facts come from the `data/` export of 2026-12-13.

### Devices

| Order | Device | Current hub | Current main entity | Used by |
| --- | --- | --- | --- | --- |
| 1 | Bathroom fan (IKEA TRETAKT) | V3, Kontor | `light.vagguttag_kattrum_tretakt` | Ventilation automation; Home, Climate |
| 2 | Living room outlet (IKEA INSPELNING) | V3, Kontor | `light.vagguttag_vardagsrum_inspelning` | Both evening scenes (7 timer automations); Home, Floorplan |
| 3 | Living room climate (IKEA, probably VINDSTYRKA) | V3, Kontor | `sensor.sensor_kontor_luftkvalitet_*` | Climate, Floorplan |
| 4 | Smoke detector (LUMI/Aqara, model to be confirmed) | V4, Kök | `sensor.sensor_kallarhall_rokdetektor_rokdetektor` | Security, Tech |
| 5 | Food cellar: Aeotec MultiSensor 6, replaced | V3, Kontor | `binary_sensor.sensor_matkallaren_multisensor_rorelse` | Both cellar light automations; Climate, Security, Tech |
| 6 | Bedroom: Aeotec MultiSensor 6, replaced | V3, Kontor | `sensor.sensor_sovrum_multisensor_*` | Climate, Floorplan, Security, Tech |

The fan goes first because it has the greatest consequence. Outlets go before battery devices because they extend the mesh. Devices 5 and 6 depend on a purchase and can move ahead of the smoke detector if the sensors arrive early.

### Names and Entity IDs

* **Device name:** `Room.Type.Function.System`, the pattern most existing devices follow, for example `Vardagsrum.Outlet.Skänklampa.Zigbee`.
* **Entity ID:** the one Home Assistant derives from the device name.
* **Exception:** keep an existing entity ID when the domain is unchanged and other configuration uses it. Dashboards and history then need no change.
* SmartThings exposes the outlets as `light`. Zigbee2MQTT is expected to expose them as `switch`. A domain cannot be renamed, so these references must change anyway and get the new name. Confirm each ID after pairing:

  | Old | Expected new |
  | --- | --- |
  | `light.vagguttag_kattrum_tretakt` | `switch.kattrum_outlet_badrumsflakt_zigbee` |
  | `light.vagguttag_vardagsrum_inspelning` | `switch.vardagsrum_outlet_skanklampa_zigbee` |
  | `sensor.sensor_kallarhall_rokdetektor_rokdetektor` | A `binary_sensor` for smoke, ID set after pairing |

## Proposed File Changes

| File | Change |
| --- | --- |
| `.gitignore` | Ignore `zigbee2mqtt/` **before** Zigbee2MQTT is installed |
| `automations.yaml` | Ventilation actions; food cellar triggers |
| `scenes.yaml` | Living room outlet; remove missing `light.vagguttag_kontor_tretakt` |
| `dashboards/home.yaml`, `climate.yaml`, `floorplan.yaml`, `security.yaml`, `tech.yaml` | Changed or removed entities |
| `data/` | New registry export after migration |
| `docs/architecture/decisions/0003-*.md` | Record the choice of local Zigbee through Zigbee2MQTT |
| `docs/architecture/overview.md`, `docs/roadmap.md`, MVP 3 | Reflect the result |

**Not touched:** `configuration.yaml`, `custom_components/`, `.storage/`.

## Standard Procedure per Device

1. Note the model on the label, and find its reset and pairing instructions on its Zigbee2MQTT device page.
2. Delete the device in the SmartThings app, and factory reset it if needed.
3. Allow joining in Zigbee2MQTT and pair the device, then turn joining off.
4. Give it a descriptive name in Zigbee2MQTT.
5. Remove the old SmartThings entities in Home Assistant. If one cannot be removed, rename it with the suffix `_smartthings_old`. Otherwise it blocks the ID.
6. Set the new entity IDs and the area.
7. Check state, control, and signal quality from the device's permanent location.
8. Update the references on the desktop, review the diff, and commit after approval.
9. On the Pi: `git status`, `git pull origin main`, `ha core check`. Reload only automations or scenes; no restart is expected.

**Rollback:** remove the device from Zigbee2MQTT, pair it with its SmartThings hub again, and revert the commit. After the deadline this restores control in the SmartThings app only, not in Home Assistant.

## Implementation Phases

### Phase 0 — Bridge the gap (before 2026-12-15)

- [ ] Create a SmartThings routine that runs the bathroom fan on a suitable schedule. Routines are expected to keep working because they do not use the paid API.
- [ ] Make sure the food cellar light is off before the deadline. Control it manually, or on a schedule, until phase 5.
- [ ] Confirm that the SmartThings app sends a notification when the smoke detector is tested.
- [ ] Keep the SmartThings integration in Home Assistant. It probably cannot be added again without a plan.
- [ ] Order sensors for phase 5 (see Open Questions).

**Verify:** the fan starts and stops from the SmartThings routine.

### Phase 1 — Local Zigbee network

- [ ] Confirm that no other Zigbee adapter, ZHA entry, or Zigbee2MQTT installation is in use.
- [ ] Add `zigbee2mqtt/` to `.gitignore`, then commit, push, and pull to the Pi. Zigbee2MQTT may store its data in the Home Assistant configuration folder, which is this repository, and that data includes the network key.
- [ ] Take a full Home Assistant backup.
- [ ] Connect the Dongle Max to a USB 2.0 port (black), with a cable that keeps it away from the Pi. If it must use Ethernet, give it a fixed IP address.
- [ ] Check that Mosquitto is running and that the MQTT integration is configured.
- [ ] Install and configure Zigbee2MQTT with the `ember` adapter and a newly generated network key.
- [ ] Before pairing anything, choose a Zigbee channel that avoids the two SmartThings hubs, the Hue bridge, and the strongest Wi-Fi. Changing it later can require pairing devices again.

**Verify:** Zigbee2MQTT starts without errors and reconnects after its own restart. On the Pi, `git status` shows no Zigbee2MQTT files.

**Stop here if this fails.** Do not remove any device from SmartThings until the network is stable.

**Suggested commit:** `Ignore Zigbee2MQTT runtime data`

### Phase 2 — Bathroom fan

- [ ] Follow the standard procedure.
- [ ] In the ventilation automation, change both actions to the new entity and to `switch.turn_on` / `switch.turn_off`.
- [ ] Update `dashboards/home.yaml` and `dashboards/climate.yaml`, and the firmware row in `dashboards/tech.yaml`.
- [ ] Remove the temporary SmartThings routine.

**Verify:** with approval, run both automation branches and confirm the trace and the physical fan. Check which state the outlet takes after a power cut. The triggers only fire when a threshold is crossed, so set the fan manually if the humidity is already high at deployment.

**Suggested commit:** `Move bathroom fan to local Zigbee`

### Phase 3 — Living room outlet and climate sensor

- [ ] Follow the standard procedure for the outlet, then the climate sensor.
- [ ] Update the outlet in both scenes, using only `state` and no light attributes.
- [ ] Remove `light.vagguttag_kontor_tretakt` from both scenes. The entity no longer exists, and its outlet now runs the fan, so it must not be replaced with the new ID.
- [ ] Update `dashboards/home.yaml`, `dashboards/floorplan.yaml`, and the firmware rows in `dashboards/tech.yaml`.

**Verify:** activate both scenes and confirm the outlet, the other lights, and that the fan is unaffected. Compare the climate values with the display on the sensor.

**Suggested commit:** `Move living room devices to local Zigbee`

### Phase 4 — Smoke detector

Safety device. Do not start until phases 2 and 3 have been stable for at least a few days.

- [ ] Confirm the model. Zigbee2MQTT support has been checked for Aqara JY-GZ-01AQ.
- [ ] Decide how to replace the SmartThings notification, which stops when the device moves. Recommended: a Home Assistant automation that notifies all household phones. No such automation exists today.
- [ ] Follow the standard procedure. Avoid firmware v21, which Zigbee2MQTT has retracted because the alarm may sound only once.
- [ ] Update the rows in `dashboards/security.yaml` and `dashboards/tech.yaml`.

**Verify:** the self-test sounds locally, and the detector's status and battery appear in Home Assistant. Test the notification separately. Check after 24 hours that the detector is still connected.

**Rollback:** if the connection is unreliable, return it to SmartThings, where it still sends notifications.

**Suggested commit:** `Move smoke detector to local Zigbee`

### Phase 5 — Replace the multisensors

- [ ] Pair the food cellar sensors and reuse the existing motion, temperature, humidity, and battery entity IDs.
- [ ] In both food cellar automations, replace the device triggers with state triggers on `binary_sensor.sensor_matkallaren_multisensor_rorelse`: to `on`, and to `off` for one minute. Entity-based triggers survive a future sensor change.
- [ ] Pair the bedroom sensor and reuse the existing temperature, humidity, and battery entity IDs.
- [ ] Remove dashboard rows without a replacement, such as tamper and possibly bedroom motion.
- [ ] Exclude the Aeotec sensors from SmartThings.

**Verify:** walk into the food cellar and confirm that the light turns on, stays on during motion, and turns off one minute after motion ends. Review both traces.

**Suggested commit:** `Replace Z-Wave multisensors with Zigbee sensors`

### Phase 6 — Close-out

- [x] With approval, disconnect the internet briefly and confirm that the migrated devices still work. Done 2026-12-22 by Rickard: Zigbee2MQTT, MQTT, and the Zigbee devices worked locally without internet.
- [x] Restart Home Assistant with approval and confirm that all devices return. Done 2026-12-22 by Rickard: all Zigbee and Telldus devices returned after the Home Assistant Core update restart.
- [x] Search the repository for remaining references to the old entities. Done 2026-12-22: no YAML file references the SmartThings, old outlet, or old multisensor entities, or a raw Zigbee address.
- [x] Decide whether to keep the SmartThings integration and the fridge and freezer dashboard rows. Decided 2026-12-19: the hubs are unplugged, the integration is removed, and the fridge, freezer, and hub firmware rows are removed from the dashboards.
- [x] Run `scripts/export_inventory.py`. Done 2026-12-22, after the switch to the Dongle Max and the SmartThings removal.
- [x] Write ADR 0003 and update the architecture overview. Done 2026-12-22.
- [x] Update the roadmap and complete MVP 3, once the remaining checks are done. Done 2026-12-22.
- [x] Confirm that a Home Assistant backup includes the Zigbee2MQTT data. Done 2026-12-22: the backup of 2026-12-21 includes the Zigbee2MQTT app and the Home Assistant settings, which contain `zigbee2mqtt/`.

**Suggested commit:** `Document local Zigbee architecture`

## Risks

| Risk | Handling |
| --- | --- |
| The fan is stuck on or off after the deadline | Phase 0 routine |
| Weak signal to the basement; one coordinator replaces two hubs | Outlets first, then move the coordinator by Ethernet |
| Some Dongle Max users report weaker signal than with older models | Check signal quality in phase 2 before moving more devices |
| The network key ends up on GitHub | `.gitignore` before installation, checked in phase 1 |
| The smoke detector loses its remote notification | Decided before the move; the detector still sounds locally |
| The Pi becomes a single point of failure | Backups; the outlets can still be controlled by their button |

## Open Questions

* **Food cellar sensors:** motion is required. Temperature and humidity need either a combined sensor or a separate one. The combined Aqara FP300 has reported problems in both ZHA and Zigbee2MQTT, so two simple sensors are recommended.
* **Bedroom sensor:** no automation in this repository uses its motion, light, UV, or tamper values. Is a simple temperature and humidity sensor enough?
* **Smoke detector:** which model is it, and who should be notified?
* **Pi location:** where is it relative to the fan and the basement?
* **UI-only configuration:** does the Energy dashboard, a template sensor, or a notification set up in the UI use any SmartThings entity? These are not visible in the repository.
