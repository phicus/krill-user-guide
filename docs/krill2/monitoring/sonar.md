---
title: Monitoring | Sonar
description: List of network locations.
lang: en-US
prev: /krill2/monitoring/host-groups
next: /krill2/monitoring/unprovisioned-onus
tags:
- krill2
- module
- monitoring
- sonar
---
# Monitoring | Sonar

An operations view that shows at a glance **which network locations have problems**. There is one card per location, colored by its worst state, and opening it shows its problems without leaving the screen.

![MonitoringSonar](/img/krill2/monitoring/vue3/list-sonar.png)

## Reading a card

Each card shows the location **name**, the **number of CPEs** that depend on it (a spinner appears until it is calculated) and a bottom strip with icons summarizing its problems.

The card **color** is the worst state among the location's equipment that is not yet handled:

| Color | Meaning |
| --- | --- |
| Green | Everything works. |
| Red | There are hosts down (*Down*). |
| Purple | There are unreachable hosts (*Unreachable*). |
| Orange | There are hosts in unknown state, or critical services while the host itself is fine. |

The bottom strip summarizes the problems of the location **that nobody has handled yet**. Only the icons that are needed appear: if the location is clean, the strip stays empty.

With the small grid, the strip shows up to three icons, without numbers:

- **One icon for hosts**, showing the worst state among the hosts with problems: circle with an exclamation mark (*Down*), magnifier over a document (*Unreachable*) or circle with a question mark (*Unknown*).
- **One icon for services**, showing the worst state among the services with problems: circle with an exclamation mark (*Critical*), warning triangle (*Warning*) or circle with a question mark (*Unknown*).
- **A first-aid icon (🏥)** if there are **handled** problems, that is, problems that already have an acknowledgement (ACK) or a downtime.

With the large grid, instead of one icon per category each state is shown with its **exact number**, in this order, hiding those that are zero:

| Icon | What it counts |
| --- | --- |
| Circle with an exclamation mark | Hosts *Down* |
| Circle with an exclamation mark | Services *Critical* |
| Magnifier over a document | Hosts *Unreachable* |
| Warning triangle | Services *Warning* |
| Circle with a question mark | Hosts and services *Unknown*, added together |
| First-aid kit (🏥) | Handled problems (with ACK or downtime), hosts and services |

Handled problems are not counted in the other icons: they appear only under the first-aid kit. Hovering over the strip shows the full host and service breakdown.

::: tip
A location can stay green and still show a warning icon: it has services in *Warning*, which do not change the card color but are worth checking.
:::

Other card details:

- Hovering the **name** shows the location comment.
- The **ⓘ** icon means the location has notes; read them on hover.

## Location detail

Clicking a card opens a **side panel** (full screen on mobile) with:

- A **map** of the location with its pending problems. Each marker opens the host or service in a new tab.
- The location **comments**.
- **Host and service counters** by state. Clicking one opens the *All* list already filtered by that location and state.
- **Problems**: up to 20 unhandled problems of the location (business impact 2 or higher), with their output text and how long they have been in that state. From the ⋮ menu of each one you can **acknowledge** or **schedule a downtime**, or remove them if they already exist.
- A **Go to location** button, which opens *All* filtered by that location.

## Top bar

- **Search**: filters the cards by name or comment.
- **Sort by**: number of CPEs (default), name or problems. With *problems* the worst locations come first: hosts down, unreachable, unknown and then services critical, warning and unknown.
- **Auto refresh**: data refreshes by itself; the interval can be changed or paused. The CPE count is updated separately, every 5 minutes.
- **⋮ Options** menu:
  - Change the **grid size** (bigger shows the per-state counters).
  - **Show or hide** the number of CPEs.
  - Enable or mute the **sound**.

These preferences (order, size, CPEs and sound) are saved per user.

## Alert sound

When a location **starts having problems**, Sonar plays a sound. It is useful on operations screens watched from a distance. It can be muted from the ⋮ menu if it becomes annoying.
