# 0004. Built-in cards and our own theme for dashboards

## Status

Accepted

## Context

The current dashboards grew over time: masonry views, decorative markdown headers, duplicated content, diagnostics mixed with everyday controls, and references to entities that no longer exist. MVP 4 (`docs/mvp/004-dashboard-redesign.md`) replaces them with a calm, exception-based set designed in `docs/dashboards/`.

The dashboards are used by the whole household, on a desktop, a wall-mounted hall panel that is always on, and phones. They must keep working through Home Assistant updates without maintenance. The real alternatives were:

| Option | Assessment |
| --- | --- |
| **Built-in cards** (sections view, tile, heading, badges) with our own theme | Native, which `CLAUDE.md` prefers. Maintained with Home Assistant itself. Less visual freedom |
| **Home Assistant Minimalist** (UI Lovelace Minimalist) | A distinctive look, but depends on the custom `button-card` and is no longer actively maintained. Every Home Assistant update risks breaking it |
| **Custom cards from HACS**, such as Mushroom | Well maintained, but each card is an extra dependency to install, update, and explain. Built-in tile cards now cover most of what they were used for |

The floor plan dashboard (ADR 0002, MVP 2) was cancelled on 2026-12-22 and is not part of the new set.

## Decision

* **Cards:** built-in Home Assistant cards only. A custom card needs a written reason and a new ADR.
* **Theme:** our own dark theme in `themes/`, loaded by the existing `frontend: themes: !include_dir_merge_named themes` in `configuration.yaml`. It sets colours only, so it cannot break when cards change.
* **Views:** the `sections` layout on every dashboard.
* **Storage:** YAML-mode dashboards in Git, as today. Layouts are prototyped in a temporary UI dashboard, copied into the YAML file, and the temporary dashboard is deleted.
* **Keys:** the existing dashboard keys and file names are kept, so links and the hall panel's start page do not change.
* **Floor plan:** `dashboards/floorplan.yaml`, its registration, its images in `www/`, and the HACS `ha-floorplan` card are removed. This supersedes ADR 0002.

The design rules and the card-by-card mapping are in `docs/dashboards/03-dashboard-transition.md`; the work is in `docs/plans/004-dashboard-redesign.plan.md`.

## Consequences

* No new dependency. Dashboards follow Home Assistant's own updates, and new built-in features become available without migration.
* The look is limited to what built-in cards and a colour theme can do. Effects that need `card-mod` or `button-card` are out of scope.
* YAML in Git keeps every dashboard versioned and reversible by reverting a commit, but dashboards cannot be edited in the UI directly. The prototype-then-copy step adds some work to every change.
* Registering, removing, or renaming a dashboard needs a restart; editing a registered YAML dashboard needs only a browser refresh.
* Hiding a dashboard or view is cosmetic. Only `require_admin` restricts access, so the Teknik dashboard is made admin-only.
* If a future need cannot be met with built-in cards, this decision should be revisited and superseded, not silently reversed.
