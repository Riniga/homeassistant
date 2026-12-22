# Plan 004 — Dashboard Redesign

## Goal

Implement MVP 4 (`docs/mvp/004-dashboard-redesign.md`): replace the current dashboards with the target in `docs/dashboards/02-dashboard-target-strategy.md`, following the approach and rules in `docs/dashboards/03-dashboard-transition.md`.

## Status

**2026-12-22: phase 0 in progress.**

## Assumptions

* The existing dashboard keys and file names are kept, so each dashboard is replaced in place, in one commit, and can be restored by reverting it.
* Registration changes need a restart; they are grouped in phase 0 and phase 8, so the redesign needs two restarts.
* Every phase is validated with the steps in document 3 before the next starts.
* The hall panel is the Huawei tablet "Panel", wall-mounted in the hall, always on.

## Proposed File Changes

| File | Change |
| --- | --- |
| `themes/` | New folder with our dark theme |
| `packages/dashboard_helpers.yaml` | New folder and file with the aggregate helpers, included as a package |
| `configuration.yaml` | Packages include; dashboard titles; register `energy-dashboard` and `rooms-dashboard`; remove `floorplan-dashboard` |
| `dashboards/home.yaml`, `security.yaml`, `climate.yaml`, `tech.yaml`, `energy.yaml` | Rewritten |
| `dashboards/rooms.yaml` | New |
| `dashboards/floorplan.yaml`, floor plan images in `www/` | Removed |
| `docs/architecture/decisions/` | New ADR for the dashboard approach; ADR 0002 marked superseded |
| `docs/architecture/overview.md`, `docs/roadmap.md` | Updated at close-out |

## Implementation Phases

### Phase 0 — Foundation

- [x] Write an ADR for the dashboard approach: built-in cards, our own theme, sections views, YAML in Git. Use the next free ADR number; mark ADR 0002 superseded. Done 2026-12-22: ADR 0004.
- [x] Create `themes/` with the dark theme. Reload themes; no restart needed. Done 2026-12-22: `themes/hemmet.yaml` (theme "Hemmet"), reloaded and checked in Home Assistant.
- [ ] Define the aggregate helpers for exceptions in YAML: door and light groups, and the "all OK" template sensor. Explain each, per `CLAUDE.md`. Written 2026-12-22 in `packages/dashboard_helpers.yaml`: `binary_sensor.dorrar_oppna`, `light.lampor_inne`, and `sensor.avvikelser`. The sensor counts smoke, doors open for 10 minutes or more, and sensors that do not respond. It is active after the phase 0 restart.
- [ ] In `configuration.yaml`: Swedish titles, register `energy-dashboard` and `rooms-dashboard` with `show_in_sidebar: false`, and remove `floorplan-dashboard`.
- [ ] Remove `dashboards/floorplan.yaml` and the floor plan images in `www/`. Remove the `ha-floorplan` card in HACS (manual).
- [ ] With approval: `ha core check`, then restart.

**Verify:** the theme can be selected; the helpers have the expected states; the dashboards keep working; the floor plan is gone. Suggested commit: `Prepare dashboard redesign: theme, helpers, and registrations`.

### Phase 1 — Hem

- [ ] Add the alarm exception ("alarm off, no one home") and the light exception (lights on when no one is home, or at night) to `sensor.avvikelser`.
- [ ] Prototype in a temporary UI dashboard, then write `dashboards/home.yaml`.
- [ ] Validate per document 3, including on the hall panel and with Jenny.
- [ ] Delete the temporary dashboard.

Suggested commit: `Rebuild Hem dashboard`.

### Phase 2 — Säkerhet

- [ ] Rewrite `dashboards/security.yaml`, including the two Verisure smoke detectors.
- [ ] Validate per document 3.

Suggested commit: `Rebuild Säkerhet dashboard`.

### Phase 3 — Klimat

- [ ] Choose the primary sensor per room.
- [ ] Rewrite `dashboards/climate.yaml`.
- [ ] Validate per document 3.

Suggested commit: `Rebuild Klimat dashboard`.

### Phase 4 — Teknik

- [ ] Rewrite `dashboards/tech.yaml`, including the diagnostics moved from other dashboards; remove the missing HACS and floor plan entities.
- [ ] Make Teknik admin-only.
- [ ] Validate per document 3.

Suggested commit: `Rebuild Teknik dashboard`.

### Phase 5 — Rum

- [ ] Write `dashboards/rooms.yaml`, one view per area, grouped by floor.
- [ ] Validate per document 3, including with Felix or Leo for their rooms.

Suggested commit: `Add Rum dashboard`.

### Phase 6 — Energi

- [ ] Add the Nord Pool integration (built-in), after approval.
- [ ] Write `dashboards/energy.yaml` with price now, today, and history. Add the price to Hem.
- [ ] Validate per document 3.

Suggested commit: `Add Energi dashboard with Nord Pool price`.

### Phase 7 — Hall panel

- [ ] Confirm that the panel is logged in as a non-admin user.
- [ ] Decide kiosk mode and the start page; set the theme on the panel.
- [ ] Validate Hem and navigation on the panel with Jenny.

Suggested commit, if configuration changes: `Set up hall panel`.

### Phase 8 — Close-out

- [ ] Set `show_in_sidebar: true` for Energi and Rum. With approval: `ha core check`, then restart.
- [ ] Update `docs/architecture/overview.md` and `docs/roadmap.md`.
- [ ] Run `scripts/export_inventory.py` and check that no dashboard references a missing entity.
- [ ] Complete MVP 4.

Suggested commit: `Complete dashboard redesign`.

## Risks / Open Questions

| Risk | Mitigation |
| --- | --- |
| Hem does not fit on the hall panel without scrolling | Check on the panel before approval; move content to other dashboards rather than shrinking it |
| Aggregate helpers become complex templates | Prefer native groups; keep one template sensor with intermediate variables |
| Restarts affect availability | Only two, both with approval and after `ha core check` |
| Missing data sources (presence, calendar, Sigenergy) | Build without them; the gaps are planned separately |

Open: kiosk mode on the hall panel (phase 7). The climate exception ("Felix rum 17 °C") needs the primary sensor per room from phase 3 and ranges per room; the phase is not yet decided.
