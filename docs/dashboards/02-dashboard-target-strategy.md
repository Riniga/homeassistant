# Dashboard Target Strategy

Document 2 of 3 in the dashboard redesign. It builds on [01-dashboard-design-foundations.md](01-dashboard-design-foundations.md) and sets the target that implementation (document 3) works towards.

**Status: draft, updated 2026-12-22.** Each decision is marked:

* **Decided**: agreed with Rickard.
* **Proposed**: Claude's recommendation, not yet confirmed.
* **Open**: needs an answer before the affected part is built.

## Purpose

The dashboards exist so that the household can **understand the state of the home at a glance and act on what is abnormal**. Everyday operation is handled by automations, wall switches, and voice; the dashboards are for insight, exceptions, and the occasional override.

### Goals

1. **Calm by default.** When everything is normal, the overview is quiet. Anything that needs attention stands out.
2. **One question per dashboard.** Each dashboard answers one clearly stated question. This continues the principle from the earlier `docs/dashboards.md`, which this folder replaces.
3. **Usable by Jenny without explanation.** The hall panel is designed for her, not for the builder.
4. **Technical detail is kept apart.** Diagnostics and maintenance live in one admin dashboard.
5. **Maintainable.** Few dependencies, stable entity IDs, versioned in Git.

### Success criteria

* Jenny can answer "is everything OK, locked, and off?" from the hall panel within a few seconds, without scrolling.
* Every abnormal condition in the [overview list](#overview-content) is visible on the overview when it occurs.
* No diagnostic or technical entity appears outside the admin dashboard.
* The old dashboards are retired, and nothing still links to them.

## Users and Roles

| User | Role | Main screen | Needs | Decision |
| --- | --- | --- | --- | --- |
| **Rickard** | Builder and admin | Desktop, phone | Everything, including diagnostics and maintenance | Decided |
| **Jenny** | Primary household user | Hall panel | Status, locked and off, daily logistics, comfort, energy and cost | Decided |
| **Felix, Leo** | Household users | Hall panel | Control lighting and heating in their own rooms | Decided |
| **Guests, house sitter** | Passive viewers | Hall panel | No dedicated content | Proposed |

Jenny's questions, all **Decided** as important:

1. Is everything OK, locked, and switched off?
2. Daily logistics: who is home, weather, calendar, waste collection.
3. Comfort: temperature and air in the rooms, lighting.
4. Energy and cost: electricity price, consumption, solar, and battery.

## Contexts and Priority

| Context | Device | Role | Priority | Decision |
| --- | --- | --- | --- | --- |
| **Desktop** | Computer | Where dashboards are designed first; analysis and history | 1 | Decided |
| **Hall panel** | Huawei tablet "Panel", wall-mounted in the hall | Jenny's main screen; glance when leaving and arriving | 2 | Decided |
| **Phone** | Rickard's phone | Remote check and a few actions | 3 | Proposed |
| **Admin** | Desktop | Diagnostics and maintenance | Within desktop | Proposed |

**Proposed:** design on the desktop first, but the overview is not done until it has been checked on the hall panel. The hall panel is Jenny's main screen, so the overview is judged there.

## Structure

**Decided:** a hybrid. An overview, dashboards that each answer one question, and one view per room for detail.

### Dashboard map (Proposed)

| # | Dashboard | Question it answers | Level | Audience |
| --- | --- | --- | --- | --- |
| 1 | **Hem** | Is everything OK, and what do I need to know today? | Overview | Everyone, hall panel |
| 2 | **Säkerhet** | Is the house safe? | Function | Everyone |
| 3 | **Klimat** | Is the indoor climate good, and is the house healthy? | Function | Everyone |
| 4 | **Energi** | What does the house use, produce, and cost? | Function | Everyone |
| 5 | **Rum** | What is in this room, and what is it doing? | Detail, one view per area, grouped by floor | Everyone |
| 6 | **Teknik** | Is the system working? | Admin | Rickard only |

```mermaid
flowchart TD
    HEM[Hem<br/>overview and exceptions]
    HEM --> SAK[Säkerhet]
    HEM --> KLI[Klimat]
    HEM --> ENE[Energi]
    HEM --> RUM[Rum<br/>one view per area]
    TEK[Teknik<br/>admin only]
```

Every exception on **Hem** links to the dashboard or room where the details are.

### Where existing content goes (Proposed)

| Earlier idea or dashboard | Goes to |
| --- | --- |
| Floor plan (`dashboards/floorplan.yaml`, ADR 0002, MVP 002) | **Decided:** retired for now. ADR 0002 is superseded when the dashboard is removed |
| "Städning & Automation" (roadmap, future) | Not a dashboard of its own. Vacuum and outdoor equipment go to their rooms; schedules and automations to **Teknik**; family presence to **Hem** |
| Outdoor: garden, watering, mower, fountain, car | The room view **Utomhus**; car charging also on **Energi** |
| Energy as described in the earlier `docs/dashboards.md`: price now, cost today and this month, consumption, history | **Energi** |
| Tech as described in the earlier `docs/dashboards.md` | **Teknik** |

## Overview Content

**Proposed.** Hem has three zones, top to bottom:

### 1. Status and exceptions

A single line or block that says "All OK" when nothing is wrong. Otherwise it lists only what is abnormal:

| Exception | Example |
| --- | --- |
| Alarm not armed when everyone is away | "Larmet är av, ingen hemma" |
| A door open or unlocked for longer than normal | "Ytterdörren olåst i 30 min" |
| Smoke, water leak | Always shown, also notified |
| Lights or outlets on when everyone is away or at night | "3 lampor tända" |
| Indoor climate outside its range | "Felix rum 17 °C" |
| A device or integration that the household depends on is offline | "Rökdetektorn källarhallen svarar inte" |

### 2. Today

Who is home, weather, calendar, waste collection, electricity price now, and solar and battery at a glance.

### 3. Quick actions

At most a handful: for example evening lighting on and off, all lights off, and the alarm, plus one-tap access to each room so that Felix and Leo can reach their own controls. Everything else lives on the function and room dashboards.

## Notifications versus Dashboard (Proposed)

| Event | Notify | Show on Hem |
| --- | --- | --- |
| Smoke, water leak, intrusion | Yes, immediately | Yes |
| Door open or unlocked too long, alarm off when nobody is home | Yes, after a delay | Yes |
| Climate out of range, device offline | No | Yes |
| Low battery, updates | No | No, only on Teknik |

## Controls and Protection (Proposed)

| Category | On the dashboard | Protection |
| --- | --- | --- |
| Lighting, scenes, ordinary outlets | Yes | None |
| Heating setpoints | On Klimat and room views, including Felix's and Leo's rooms | Confirmation |
| Lock, alarm | On Säkerhet | Confirmation; alarm code as required by Verisure |
| Ventilation and other automated equipment | Show status and whether an automation controls it | Confirmation for manual override |
| Diagnostics, restarts, reloads | Only on Teknik | Confirmation |

## Privacy

**Decided:** cameras and presence may be visible on the hall panel. This is a conscious choice: guests in the hall can see them.

Hiding a view from a user is cosmetic in Home Assistant, so Teknik is kept admin-only and contains nothing sensitive beyond technical state.

## Visual Language (Proposed)

* **Language:** Swedish labels with the household's own names for rooms and things. The technical device names (`Rum.Typ.Funktion.System`) are never shown.
* **Theme:** dark, for the always-on hall panel. The desktop follows the same theme for consistency.
* **Colour:** colour only carries meaning. Red = act now, amber = attention, neutral = normal. Green is used sparingly, for example to confirm "locked" or "armed".
* **Icons:** one icon family, the same icon for the same kind of thing everywhere.
* **Layout:** the same grid on every dashboard; the hall panel overview fits on one screen without scrolling.
* **Hall panel:** **Decided:** always on, permanently powered. A dark theme matters all the more.

## Admin Dashboard: Teknik (Proposed)

* Zigbee, Telldus, MQTT, ESPHome, Matter, and UniFi health
* Unavailable devices and entities
* Low batteries
* Updates and backups
* Automations: last run and errors

## Gaps

Mapping Jenny's questions and the overview to what the home can answer today, from the [inventory](../../data/homeassistant_inventory.md):

| Need | Today | Gap | Priority |
| --- | --- | --- | --- |
| Doors open or closed | Verisure opening sensors on the entrances, patio doors, and media cabinet | Windows have no sensors | Proposed: low |
| Locked | Yale lock on the Groventre door, Verisure alarm | Other doors can only report open or closed. Accepted | Decided |
| Lights left on | Hue and Plejd lights, a few outlets | Several rooms have no controllable lighting | Proposed: low |
| Who is home | `person` for all four, but only Rickard has phone tracking | Presence for Jenny, Felix, and Leo | High |
| Calendar | None | Family calendar integration | High |
| Waste collection | None | Integration for the local collection schedule | Medium |
| Electricity price and cost | None | **Decided:** Nord Pool spot price as the interim source | High |
| Solar and battery | Sigenergy installed in HACS, no entities | Needs a Sigenergy upgrade, planned after Christmas 2026, then the integration | High |
| Consumption | Only individual outlets and the car | Whole-house consumption, from Sigenergy or a meter | High |
| Climate per room | Most rooms | Kök, Kontor, Leos rum | Medium |
| Water leak | None | Leak sensors at the washer, dishwasher, and water heater | Medium |
| Washer and dryer done | None | Power-measuring outlets or integrations | Low |

The gaps are not part of the dashboard work itself. Each is planned separately, and a dashboard that needs a missing source is built without it and completed later.

## Technical Approach and Implementation

**Decided:** built-in Home Assistant cards with our own dark theme; not *Home Assistant Minimalist*, which is a custom component whose project is looking for new maintainers.

The technical approach, design rules, and where every current card goes are in [03-dashboard-transition.md](03-dashboard-transition.md). The implementation order and its status are in `docs/plans/004-dashboard-redesign.plan.md`.

## Answered Questions

| Question | Answer (2026-12-22) |
| --- | --- |
| Floor plan | Retired for now |
| Felix and Leo | Control lighting and heating in their rooms from the hall panel |
| Electricity price | Nord Pool until Sigenergy is integrated after Christmas |
| Hall panel | Always on, permanently powered |
| `docs/dashboards.md` | Replaced by this folder; removed |
| Lock | Only the Groventre door can be locked from Home Assistant; other doors report open or closed |
| Theme | Built-in cards with our own dark theme |
