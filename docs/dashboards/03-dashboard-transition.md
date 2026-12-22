# Dashboard Transition

Document 3 of 3 in the dashboard redesign. It describes how the current dashboards become the target in [02-dashboard-target-strategy.md](02-dashboard-target-strategy.md): the technical approach, the design rules every dashboard follows, and where every current card goes.

The phases, tasks, and their status live in the implementation plan, `docs/plans/004-dashboard-redesign.plan.md`. This document is the lasting reference; the plan tracks the work.

**Status: draft, 2026-12-22.** Decisions are marked **Decided**, **Proposed**, or **Open**, as in document 2.

## Current State

| Dashboard | Key | File | Content | Target |
| --- | --- | --- | --- | --- |
| Hemmet | `home-dashboard` | `dashboards/home.yaml` | Mixed overview: presence, weather, security, lights, vacuum, car, ventilation | **Hem** |
| Säkerhet | `security-dashboard` | `dashboards/security.yaml` | Alarm, locks, doors, cameras, motion, smoke, car | **Säkerhet** |
| Klimat | `climate-dashboard` | `dashboards/climate.yaml` | Climate per room, outdoors, ventilation, history | **Klimat** |
| Teknik | `tech-dashboard` | `dashboards/tech.yaml` | HA, backups, apps, UniFi, Hue, batteries, firmware | **Teknik** |
| Planritning | `floorplan-dashboard` | `dashboards/floorplan.yaml` | Floor plan with `picture-elements` | Retired |
| — | not registered | `dashboards/energy.yaml` | Empty | **Energi** |
| — | — | — | — | **Rum** (new) |

What the current set does well, and keeps: one dashboard per question, Swedish names, YAML in Git.

What changes:

* Every dashboard shows everything with equal weight; nothing is exception-based.
* All views use the older `masonry` layout, which can reorder cards unpredictably.
* Each dashboard starts with a decorative markdown header.
* Content is duplicated: doors, alarm, presence, and ventilation appear on two dashboards each.
* Some readings are misleading: "Temperatur inomhus" on Hemmet is the laundry room.
* Several rooms report the same measurement from two systems (Telldus and Verisure in Tvättstuga, Netatmo and Verisure in TV-rum), shown side by side.
* Diagnostic entities (Verisure network state, battery levels) are mixed into household dashboards.
* Two Verisure smoke detectors (TV-rum, Tvättstuga) are on no dashboard.
* `dashboards/tech.yaml` references two entities that no longer exist: `update.hacs_update` and `switch.hacs_pre_release`.

## Technical Approach

| Topic | Decision | Status |
| --- | --- | --- |
| Cards | Built-in Home Assistant cards only. A custom card needs a written reason and an ADR | Decided (ADR 0004) |
| Theme | Our own dark theme, in a new `themes/` folder. It sets colours only, so it cannot break on updates. This also resolves the open question in the architecture overview about the missing `themes/` folder | Decided (ADR 0004) |
| Views | `sections` layout everywhere. Grid-based, predictable on every screen width | Decided (ADR 0004) |
| Storage | YAML-mode dashboards in Git, as today | Decided (ADR 0004) |
| Building | Prototype in a temporary UI dashboard with the visual editor, then copy the YAML into the file in Git. The temporary dashboard is deleted when done | Decided (ADR 0004) |
| Keys and files | Keep the existing keys and file names, so links and the hall panel's start page do not change. Only titles change. New: `energy-dashboard` (existing file) and `rooms-dashboard` (`dashboards/rooms.yaml`) | Decided (ADR 0004) |
| Restarts | Registering or removing a dashboard, or changing its title, requires a restart. All such changes are made together in one phase, so the redesign needs one restart at the start and one at the end. Editing a registered YAML dashboard needs only a browser refresh | Proposed |
| New helpers | Exceptions need a few aggregate entities: groups for doors and lights ("any open", "any on", which also gives "all lights off"), and one template sensor for "all OK" or the number of exceptions. Defined in YAML so that they are versioned. Exact list decided in the plan | Proposed |
| Hall panel | Logged in as a non-admin user. Teknik is admin-only. Kiosk mode, start page, and screen settings decided when the panel phase starts; Kiosk Mode from HACS is installed today but is a custom component | Open |
| Floor plan | `dashboards/floorplan.yaml` and its registration are removed. ADR 0002 is marked superseded. The `www/` floor plan images and the HACS `ha-floorplan` card are removed in the same step | Decided (ADR 0004) |

## Design Rules

Every new dashboard follows these rules. They turn the principles in document 1 into concrete choices.

### Layout

* **View type:** `sections`. One view per dashboard, except Rum, which has one view per area.
* **Top:** badges for the dashboard's headline state, for example "Larm: av", "2 dörrar öppna".
* **Sections:** each starts with a `heading` card. Ordered by importance, top left first.
* **No decorative headers.** The dashboard title and badges replace the markdown headers.
* **History** (`history-graph`, `statistics-graph`) only at the bottom of function dashboards, never on Hem.
* **Hall panel:** Hem fits on one screen without scrolling. Checked on the panel before Hem is approved.

### Cards

| Purpose | Card |
| --- | --- |
| A single thing, with state and optional control | `tile` |
| A section title, with optional link and small badges | `heading` |
| A long list of similar readings, mostly on Teknik | `entities` |
| Something that is only relevant when abnormal | Any card with a `visibility` condition |
| Camera | `picture-entity` |
| Heating | `thermostat` or `tile` with features |
| Trends | `history-graph`, `statistics-graph` |
| Recent events | `logbook` |

### Exceptions

* An exception is shown with a `visibility` condition: the card exists but only appears when the state is abnormal.
* Hem's status line shows "Allt OK" when there are no exceptions, built from the aggregate helper.
* Every exception links (`tap_action: navigate`) to where the details are.

### Content

* **One primary sensor per measurement and room.** Where two systems measure the same thing, the most accurate or local one is shown. The others are only on Teknik, or hidden.
* **One home per entity.** An entity is shown with controls in one place. Elsewhere it appears at most as a status or exception that links there.
* **Names:** the household's own Swedish names, set with `name:` in the card. Technical device names are never shown.
* **Icons:** Material Design Icons (`mdi:`), the same icon for the same kind of thing.
* **Colour:** from the theme, never hard-coded in a card.
* **No diagnostics** outside Teknik: battery levels, signal strength, network state, firmware.

### Controls

As in document 2: lighting, scenes, and ordinary outlets without protection; lock, alarm, heating, and manual override of automated equipment with confirmation (`confirmation:` on the action).

## Where Current Content Goes

### Hemmet → Hem, and spread out

| Current card | Goes to |
| --- | --- |
| Markdown header | Removed |
| Närvaro: persons, "Någon hemma", "Alla hemma" | **Hem**, Today. The two template sensors are kept for exceptions |
| Klimat: weather, outdoor readings | **Hem**, Today: weather and outdoor temperature. The rest to **Klimat** |
| "Temperatur inomhus" (laundry room) | Removed from Hem; the laundry room is on **Klimat** |
| Säkerhet: alarm, lock, doors | **Hem**, exceptions and alarm quick action. Details on **Säkerhet** |
| Lampor & snabbstyrning | **Hem**, quick actions: the evening scenes and "all lights off". Single lights to **Rum** |
| Städning: robot vacuum | **Rum**: Hall. Vacuum problems become an exception on Hem |
| Bil | **Rum**: Utomhus. Charging on **Energi**, lock on **Säkerhet** |
| History "Klimat senaste 24h" | **Klimat** |
| Ventilation | **Klimat** |

### Säkerhet → Säkerhet

| Current card | Goes to |
| --- | --- |
| Markdown header | Removed |
| Larm & närvaro | Alarm on **Säkerhet**; presence on **Hem**; Verisure network state on **Teknik** |
| Lås: Groventre lock, door, doorbell | **Säkerhet** |
| Lås: cat flap | **Rum**: Groventre, together with the pets |
| Dörrar & öppningar | **Säkerhet**; open doors are also exceptions on **Hem** |
| Cameras (3) | **Säkerhet** |
| Rörelse: bedroom, food cellar | **Rum**: Sovrum and Matkällare |
| Brand & risk: smoke detector | **Säkerhet**, with the two Verisure smoke detectors added. Battery to **Teknik**. Vacuum water warnings to **Rum**: Hall |
| Bil: lock, doors, windows | **Rum**: Utomhus. The car lock also on **Säkerhet** |
| History "Säkerhetshändelser" | **Säkerhet**, as a `logbook` card |

### Klimat → Klimat

| Current card | Goes to |
| --- | --- |
| Markdown header | Removed |
| Beslutsstöd ventilation | **Klimat**, Ventilation section, with the automation's on or off state as status |
| Utomhus | **Klimat**, Ute section |
| Tvättstuga, Rum, Källare / förråd / vind, Luftkvalitet | **Klimat**, one tile per room with the primary sensor. Air quality (PM2.5, VOC) added for Vardagsrum |
| Thermostat Felix | **Klimat** and **Rum**: Felix rum |
| History graphs (3) | **Klimat**, bottom |

### Teknik → Teknik

Largely kept, reorganised into sections: Home Assistant, backups, apps, network, Zigbee and Telldus, batteries, updates. Changes:

* Remove `update.hacs_update`, `switch.hacs_pre_release`, and `update.ha_floorplan_update`.
* Add Zigbee2MQTT and Telldus health, and the diagnostics moved from other dashboards.
* Add unavailable devices and the automation status listed in document 2.

### Planritning → retired

Removed together with its registration and assets. See [Technical Approach](#technical-approach).

### New content

| Content | Dashboard |
| --- | --- |
| Lights per room (Hue, Plejd) | **Rum** |
| Pets and cat flap | **Rum**: Groventre |
| Mower, irrigation, fountain, outdoor lights, car | **Rum**: Utomhus |
| Media players | **Rum**, in the room where they are |
| Electricity price (Nord Pool) | **Energi**, and price now on **Hem** |
| Solar, battery, consumption | **Energi**, when Sigenergy is integrated |

## Validation

For every dashboard, in this order:

1. **Desktop:** the YAML parses, and every entity exists in the latest registry export.
2. **Home Assistant:** refresh the browser; no card shows an error or "entity not available".
3. **Desktop check:** layout and content match this document.
4. **Hall panel:** for Hem, and any dashboard reachable from it: readable, no scrolling on Hem, touch targets large enough.
5. **Household:** Jenny, and for Rum also Felix or Leo, can do the dashboard's main task on the first try.

## Rollback

* A YAML dashboard is restored by reverting its file in Git and refreshing the browser. No restart is needed.
* Registration changes are reverted in `configuration.yaml` and need a restart.
* Each dashboard is replaced in its own commit, so reverting that commit restores the old version.
