# 0003. Local Zigbee with Zigbee2MQTT

## Status

Accepted

## Context

Four Zigbee devices (two outlets, a climate sensor, and a smoke detector) and two Z-Wave multisensors were connected through two SmartThings hubs. SmartThings required a paid API plan from 2026-12-15, and that plan does not appear to be available in Sweden. Home Assistant would lose the devices, including the bathroom fan used by the ventilation automation and the basement smoke detector.

The goal was local control: devices that keep working without the internet or a vendor API. The real alternatives were:

| Option | Assessment |
| --- | --- |
| **ZHA** (built into Home Assistant) | Native, which `CLAUDE.md` prefers. One third-party guide reports the Aqara smoke detector (JY-GZ-01AQ) as broken in ZHA |
| **Zigbee2MQTT** | Lists the smoke detector as supported. Needs the Mosquitto broker and the MQTT integration, and runs as a separate app |
| **Another hub with a cloud API** | Repeats the dependency that caused the problem |

For the Z-Wave multisensors, the options were a Z-Wave radio in the Pi, replacing them with Zigbee sensors, or pairing them with the TellStick ZNet Lite v2 already in the house.

## Decision

* **Zigbee:** Zigbee2MQTT with a SONOFF Dongle Max (EFR32MG24, `ember` adapter) connected by USB to the Home Assistant Pi, on Zigbee channel 11. A ConBee II was used as a temporary coordinator from 2026-12-14 to 2026-12-19.
* **Z-Wave:** the two Aeotec MultiSensor 6 units are paired with the existing TellStick ZNet Lite v2 and reach Home Assistant through the Telldus Live integration. No Z-Wave radio is added for now.
* **Secrets:** Zigbee2MQTT stores its data, including the network key, in `zigbee2mqtt/` inside the configuration folder. The folder is ignored by Git and is expected to be covered by Home Assistant's backups; this is to be confirmed in plan 003.
* **Naming:** device names follow `Room.Type.Function.System` with `Zigbee` or `Telldus` as the system, and entity IDs are derived from them.

## Consequences

* The Zigbee devices no longer depend on a vendor cloud and are expected to work without the internet; the offline test is pending in plan 003. The smoke alarm reaches Home Assistant locally, but the push notification to the phones still needs the internet.
* Departing from the "prefer native" rule adds the Mosquitto and Zigbee2MQTT apps to maintain, and MQTT discovery between them and Home Assistant.
* The Telldus devices still depend on Telldus' cloud and are polled once a minute. A local Telldus API, or a Z-Wave radio, would remove that dependency; this is noted as a possible next step in plan 003.
* The Pi and its USB radio are a single point of failure for Zigbee. The outlets can still be operated by their own buttons.
* Changing the coordinator to another adapter type forms a new network: every device must be paired again, and Zigbee2MQTT removes and recreates the Home Assistant entities. Switch and update entity IDs were restored automatically in 2026-12; sensor entity IDs had to be renamed by hand. A future coordinator change should plan for this.
* If ZHA's support for the smoke detector is confirmed later, moving to ZHA would remove the extra apps, but it also means pairing every device again. This decision should then be revisited and superseded, not silently reversed.
