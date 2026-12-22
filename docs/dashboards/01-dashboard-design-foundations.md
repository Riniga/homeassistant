# Dashboard Design Foundations

Document 1 of 3 in the dashboard redesign:

1. **Foundations** (this document): what good home dashboards are based on, and what must be considered and decided.
2. **Target strategy** (`02-…`): our goals, chosen structure, and plan.
3. **Implementation**: build the new dashboards one at a time and replace the current ones.

This document is deliberately independent of our current dashboards, devices, and technical solution. It is based on public guidance (see [Sources](#sources)). Most of it is practitioner experience, not research, so numbers such as "three seconds" are rules of thumb.

## Core Principles

### 1. The dashboard is not the main interface

A smart home works best when things happen by themselves (automations) or by the means people already use (wall switches, buttons, voice). The dashboard is for **insight, exceptions, and overrides**, not for everyday operation.

* Every everyday function should also work without the dashboard. Someone who only uses wall switches must still be able to live in the house.
* Optimise for **the person in the household who is least interested** in the technology, not for the builder. If the lights, heating, and front door just work, the rest of the household is satisfied.
* If a dashboard control is used every day, that is a signal to consider an automation or a physical control instead.

### 2. Calm: inform without demanding attention

From Weiser and Brown's *calm technology*, as summarised by Amber Case:

* Require the smallest possible amount of attention.
* Inform and create calm, rather than anxiety.
* Use the periphery: information should be readable in passing, without stopping.

In practice: a normal home should look **quiet**. Movement, colour, and warnings are reserved for things that need action.

### 3. Glanceable: the state of the home in seconds

* A person should understand "is everything OK?" within about **three seconds**.
* The most common mistake is **data dumping**: every sensor shown with equal weight.
* A dashboard is an editorial choice. Deciding what to leave out matters as much as what to include.
* For a wall display, the important things must be visible **without scrolling**. If it scrolls, it is too busy.

### 4. Overview first, details on demand

Shneiderman's information-seeking mantra: *overview first, zoom and filter, then details on demand.*

* **Level 1, overview:** the status of the whole home, exceptions, and the few most common actions.
* **Level 2, area or function:** a room, or a system such as climate or security.
* **Level 3, detail:** history, graphs, settings, diagnostics.

Put headline status at the top and supporting detail below (the *inverted pyramid*).

### 5. Exceptions over states

Show what is **abnormal or needs action**, not everything that is normal.

* "2 windows open" is more useful than 14 window sensors that say "closed".
* "Front door unlocked for 30 minutes" is more useful than the lock's state history.
* Lists that are empty when everything is fine (open doors, lights left on, low batteries, unavailable devices) give a quiet screen in normal cases.

The dashboard and notifications have different roles:

| Channel | Role |
| --- | --- |
| **Notification** | Interrupts. Only for what needs action now: smoke, water leak, intrusion, a door left open. |
| **Dashboard** | Waits to be read. Status, exceptions that can wait, and the context behind a notification. |

### 6. Consistent meaning

* **Colour carries meaning**, never decoration. For example red = danger or action needed, amber = warning, green or neutral = OK. Use the same mapping everywhere.
* **One icon family**, used consistently.
* **Same names** as the household uses for rooms and things, not technical IDs.
* **Same placement**: the same kind of information in the same place on every view.

### 7. Designed for the context, not one size for all

The same content does not work on every screen.

| Context | Typical use | Design consequences |
| --- | --- | --- |
| **Wall panel** (shared, always on) | A glance in passing; a few common actions | One screen, no scrolling, large touch targets, dark theme, dims or sleeps when idle, no sensitive content in plain view |
| **Phone** (personal, on the go) | "Is everything OK at home?", a few remote actions | One column, one-handed use, the most important things first |
| **Desktop or tablet** (sitting down) | Analysis, history, planning | Higher information density is acceptable |
| **Admin** (the builder) | Diagnostics, maintenance, debugging | Kept away from everyone else |

A layout designed on a large monitor is usually unusable on a small wall tablet.

### 8. Built for the household, tested with the household

* Test whether a partner, child, or guest can use a control correctly on the **first try**. If not, make it larger, clearer, or remove it.
* People worry about pressing the wrong button and breaking something. Fewer, clearer controls build confidence.
* Critical actions (unlock, disarm, heating off) need protection against accidental touches.

## What Must Be Considered

The topics below are the basis for the decisions in document 2.

### Users and roles

* Who are the users: adults, children, guests, house sitter, the builder?
* What does each need to **see** and to **do**?
* Who should **not** see certain things (cameras, presence, location)?

### Contexts and devices

* Which screens are used: wall panel, phones, tablets, computers, TV?
* Where is each wall panel placed, and what is done in that place (hall: leaving and arriving; kitchen: daily logistics)?
* Should a wall panel be general, or specific to the room it is in?

### Jobs to be done

Start from what people want to get done, not from the devices. Typical jobs in a home:

| Job | Typical question |
| --- | --- |
| **Overall status** | Is everything OK? Is anything wrong? |
| **Leaving home** | Is anything open, unlocked, or left on? |
| **Arriving home** | What has happened while we were away? |
| **Bedtime and night** | Is the house locked, are the lights off, is the alarm on? |
| **Comfort** | Is the temperature and air right, room by room? |
| **Security** | What happened at the doors, cameras, and alarm? |
| **Energy** | What are we using and producing, and what does it cost now? |
| **Daily logistics** | Who is home, weather, calendar, waste collection, reminders |
| **Appliances** | Is the washer done, the dishwasher, the robot vacuum? |
| **Outdoors** | Garden, watering, mower, outdoor lighting, car charging |
| **Media** | What is playing where? |
| **Pets** | Are the pets in or out, have they been fed? |
| **Maintenance** | Low batteries, offline devices, updates, backups |

Mapping these jobs to what the home can actually answer **shows what is missing**. Example: "is anything open?" needs door and window sensors on the relevant openings.

### Organising principle

The main choice is how to divide the dashboards and views:

| Structure | Strengths | Weaknesses | Suits |
| --- | --- | --- | --- |
| **Rooms or areas** | Matches how people think about the home; easy to find things; can be generated from areas and floors | Whole-house questions ("anything open?") need a visit to every room | Households, wall panels in a room |
| **Functions or systems** (lighting, climate, security, energy) | Good for whole-house questions and comparisons | Further from everyday thinking | Power users, analysis |
| **Jobs or scenarios** (leaving, night, morning) | Very direct for common situations | Hard to cover everything; can duplicate content | Wall panel by the entrance, phone |
| **Floor plan** | Intuitive overview of what is on or open | Laborious to maintain; hard to read on small screens | Large wall panel, overview |
| **Hybrid** | Overview + rooms + a few functions | Requires discipline to avoid duplication | Most homes |

Most guides land on a **hybrid**: a common overview, then rooms for detail, plus a few function views for systems that do not belong to one room (security, energy, climate) and a separate admin view.

### Navigation and depth

* How many dashboards and views? Fewer is easier to learn.
* At most about three levels: overview → area or function → detail.
* Is everything reachable from the overview in one or two taps?
* Recommended card count per view varies (one guide says 20–30 at most); all agree that fewer is better.

### Exceptions and notifications

* Which events notify, and which are only shown on the dashboard?
* What does the overview show when something is wrong, and does it link to the details?
* How is an exception acknowledged or cleared?

### Control and safety

* Which controls belong on the dashboard at all? Which should stay physical or automated?
* Which actions need confirmation or protection (locks, alarm, heating, ventilation, power)?
* Should the dashboard show that an automation is controlling something, so that a manual change is not overwritten without warning?

### Privacy and security

* A shared screen is seen by guests. Cameras, presence, and location must not be visible by default; blurred images that require a tap are one option.
* Hiding dashboards or views from a user is **cosmetic** in Home Assistant: the page can still be reached through its address. Real separation requires separate non-admin users and admin-only dashboards. This affects how sensitive content is placed.

### Visual language

* Theme: a dark theme is recommended for always-on screens.
* Consistent colours, icons, names, and placement (see principle 6).
* Grid and density: a predictable grid of two to four columns that collapses to one column on a phone.
* Dynamic content (camera images, lists that grow) should not push other content around.

### Maintenance and health

* A dedicated view, for the admin only, for low batteries, unavailable devices, updates, and backups.
* Hide diagnostic entities instead of deleting them.

### Reliability and long-term maintainability

* The dashboard must work when the internet is down, as far as the devices allow.
* Fewer custom components means fewer things that break on updates.
* Generated (built from areas and floors) or curated (built by hand)? Generated content needs less maintenance but gives less control. Curated content gives the best result but must be updated when things change.
* Dashboards depend on stable entity IDs and names. A naming standard pays off here.
* A wall panel needs power, mounting, screen protection (dimming, sleep), and automatic recovery after a restart.

## Common Pitfalls

* Every device on the main page ("data dumping").
* A dashboard built for the builder, which the rest of the household does not use.
* Several dashboards that show the same thing in different ways.
* Raw values without context (a temperature without "too warm or OK").
* Colour used for decoration, so warnings disappear.
* Controls for critical equipment that are easy to press by mistake.
* Cameras and presence visible on a shared screen.
* Diagnostic and technical entities on the household's views.
* A dashboard that depends on many custom components that are no longer maintained.

## Decisions for Document 2

The target strategy needs to answer the following:

1. **Users and roles:** who uses which dashboard, and what each must see and do.
2. **Contexts:** which screens to design for, and in what order (phone, wall panel, desktop, admin).
3. **Jobs:** which jobs to support, in priority order.
4. **Structure:** the organising principle (most likely a hybrid) and the list of dashboards and views.
5. **Overview content:** what the overview shows in a normal case and when something is wrong.
6. **Notifications:** the split between notifications and dashboard.
7. **Controls:** which controls belong on the dashboard, and which need protection.
8. **Privacy:** where cameras, presence, and location may be shown.
9. **Visual language:** theme, colour semantics, icons, naming, and grid.
10. **Maintenance:** contents of the admin view.
11. **Gaps:** what is missing in devices, sensors, or data for the prioritised jobs.
12. **Technical approach**, decided last: built-in features versus custom components, generated versus curated, and how the dashboards are versioned in Git.

## Sources

Official Home Assistant:

* [Can the rest of my household use Home Assistant?](https://www.home-assistant.io/faq/household-use/)
* [Dashboards](https://www.home-assistant.io/dashboards/), [Sections](https://www.home-assistant.io/dashboards/sections/), [Views](https://www.home-assistant.io/dashboards/views/), [Badges](https://www.home-assistant.io/dashboards/badges/)
* [2025.4: Areas dashboard](https://www.home-assistant.io/blog/2025/04/02/release-20254/), [2025.12: Home dashboard](https://www.home-assistant.io/blog/2025/12/03/release-202512/)
* [Battery condition and the Maintenance dashboard](https://www.home-assistant.io/conditions/battery.is_low/)

Design theory:

* [Calm technology (Wikipedia)](https://en.wikipedia.com/wiki/Calm_technology), [Principles of calm technology (O'Reilly)](https://oreilly.com/content/principles-calm-technology-we-are-not-bad-at-technology-technology-is-bad-at-us)
* [The information-seeking mantra (Recorded Future)](https://www.recordedfuture.com/blog/information-seeking-mantra)
* [Six principles of dashboard information architecture (GoodData)](https://gooddata.com/blog/six-principles-of-dashboard-information-architecture)
* [Dashboards (Carbon Design System)](https://carbondesignsystem.com/data-visualization/dashboards)
* [Dashboard design best practices (Toptal)](https://www.toptal.com/designers/ui/dashboard-design-best-practices)

Practitioner guides and community:

* [Smart home dashboard UX design (Developex)](https://developex.com/blog/smart-home-dashboard-ux-design/)
* [How do I build a smart home dashboard? (ctrlspace)](https://ctrlspace.sg/guides/build-a-great-dashboard.html)
* [Wall tablet command centre (Botmonster)](https://botmonster.com/smart-home/smart-home-dashboard-wall-mounted-tablet/)
* [Home Assistant dashboard design (SmartHomeAutomate)](https://www.smarthomeautomate.com/learn/home-assistant-dashboard-design)
* [Home Assistant dashboard setup guide (SmartHomeSensei)](https://www.smarthomesensei.com/articles/home-assistant-dashboard-setup-guide/)
* [Home Assistant mobile dashboard (HomeAutoCentral)](https://homeautocentral.com/home-assistant-mobile-dashboard/)
* [Create a smart home that works for the whole family (Yahoo Tech)](https://tech.yahoo.com/home/articles/create-smart-home-works-whole-150013299.html)
* [Feature request: user access control for dashboards](https://community.home-assistant.io/t/feature-request-full-user-access-control-for-built-in-dashboards/988850)
* [Per-user dashboard visibility](https://community.home-assistant.io/t/per-user-lovelace-dashboard-how/323714)
