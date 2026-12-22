# MVP 4 — Dashboard Redesign

## Purpose

Replace the current dashboards with a calm, exception-based set that the whole household can use, built to last. The reasoning is in `docs/dashboards/`: foundations (01), target strategy (02), and transition (03).

## Scope

* Six dashboards: Hem, Säkerhet, Klimat, Energi, Rum, and Teknik, as defined in `docs/dashboards/02-dashboard-target-strategy.md`.
* Built-in cards with our own dark theme, following the design rules in `docs/dashboards/03-dashboard-transition.md`.
* The aggregate helpers that the exceptions on Hem need.
* The hall panel set up as Jenny's main screen.
* Retiring the floor plan dashboard, which replaces MVP 2.

## Acceptance Criteria

- [ ] All six dashboards are built, registered, and follow the design rules in document 3.
- [ ] Jenny can answer "is everything OK, locked, and off?" from the hall panel within a few seconds, without scrolling.
- [ ] Every exception listed for Hem in document 2 appears on Hem when it occurs, verified with at least one real case per kind.
- [ ] Felix or Leo can control the lighting or heating in their room from the hall panel on the first try.
- [ ] No diagnostic entity appears outside Teknik, and Teknik is admin-only.
- [ ] The floor plan dashboard, its assets, and the `ha-floorplan` card are removed, and ADR 0002 is superseded.
- [ ] Every dashboard has passed the validation steps in document 3, including on the live Home Assistant Pi.
- [ ] `docs/architecture/overview.md` and `docs/roadmap.md` describe the new dashboards.

## Status

Planned. Strategy agreed 2026-12-22. See `docs/plans/004-dashboard-redesign.plan.md`.

## Out of Scope

* Filling the gaps listed in document 2 (presence, calendar, waste collection, Sigenergy, sensors). Each is planned separately; a dashboard is built without a missing source and completed later.
* Solar, battery, and whole-house consumption on Energi, until the Sigenergy upgrade is done.
* Custom cards, unless a later decision with an ADR adds one.
