---
title: Monitoring
description: Monitoring of network devices and services.
lang: en-US
prev: null
next: /krill2/monitoring/alarms
tags:
- krill2
- module
- monitoring
---
# Monitoring

Monitoring is the Krill application where whoever manages the network (the operations team, or the person in charge of a small internet provider) sees its status: the **hosts** (CPEs, OLTs, routers, switches...) and the **services** checked on each of them. The data comes from Icinga through the Krill backend, and the application lets you locate a problem, understand its cause and act on it: acknowledge it, schedule a downtime or launch diagnostics.

![MonitoringDashboard](/img/krill2/monitoring/vue3/dashboard-light.png)

With Monitoring you can:

- See a summary of problems and recent activity on the home page.
- List and filter all hosts and services, and compare them in the [Matrix](/krill2/monitoring/matrix) view with configurable columns.
- Locate elements on a map, in a topology tree or by location ([Sonar](/krill2/monitoring/sonar)).
- Open the detail of a [host](/krill2/monitoring/host) or a [CPE](/krill2/monitoring/cpe): services, graphs, history, diagnostics and settings.
- Check the global [history](/krill2/monitoring/history) of state changes and notifications, the [host events](/krill2/monitoring/host-events) and the [CWMP sessions](/krill2/monitoring/cwmp-table).
- Review the [status of the PONs](/krill2/monitoring/pon-status) of an OLT and the [ONUs pending provisioning](/krill2/monitoring/unprovisioned-onus).

## Access and navigation

Monitoring appears in the application launcher. When you enter, the home page opens, and the side menu gives access to the rest of the screens:

| Menu entry | Route | What it is for |
|---|---|---|
| Home | `/monitoring` | Summary of problems, activity and notifications |
| All resources | `/monitoring/all` | List of hosts and services with filters. Contains the [Alarms](/krill2/monitoring/alarms) and [Problems](/krill2/monitoring/problems) quick links |
| [Host groups](/krill2/monitoring/host-groups) | `/monitoring/host-groups` | Count of hosts by state in each group |
| [Sonar](/krill2/monitoring/sonar) | `/monitoring/sonar` | One card per location, colored by its worst state |
| [Unprovisioned ONUs](/krill2/monitoring/unprovisioned-onus) | `/monitoring/unprovisioned` | OLTs with pending ONUs and their ONUs |
| [PONs Status](/krill2/monitoring/pon-status) | `/monitoring/pon-status` | OLT → PON tree and ONU status |
| [WorldMap](/krill2/monitoring/worldmap) | `/monitoring/worldmap` | Hosts with coordinates on a map |
| [Matrix](/krill2/monitoring/matrix) | `/monitoring/matrix` | Comparison table with one metric per column |
| [Smart Tree](/krill2/monitoring/smart-tree) | `/monitoring/smart-tree` | Topology of hosts and locations |
| [CWMP table](/krill2/monitoring/cwmp-table) | `/monitoring/cwmp` | CWMP sessions of the CPEs |
| [History](/krill2/monitoring/history) | `/monitoring/history` | State changes and notifications in a date range |
| [Host Event](/krill2/monitoring/host-events) | `/monitoring/host-events` | Filterable host events |

Almost all views read the filter from the top search bar and save it in the URL, so **copying the address shares exactly the same result**. How to write those filters is explained in [Search and bookmarks](/krill2/monitoring/search).

::: tip
This guide describes the Vue 3 version of the module. The screens keep the same URLs and the same search filters as the previous version, so saved links and [widgets](/krill2/widgets) embedded in customer websites keep working.
:::

## Home dashboard

The home page is a dashboard with five panels. All of them show only what reaches the **minimum business impact** chosen in the header (from 0, *None*, to 5, *Critical*).

| Panel | What it shows |
|---|---|
| Network summary | Hosts and services by state (up, critical, down, warning, unknown, pending), with the "handled" variant of each, and whether Icinga is running |
| Host problems | Hosts with an unhandled problem, sorted by business impact, and a *View all* link |
| Service problems | The same for services |
| Problem history (last 24 h) | Last 20 state changes |
| Latest notifications | Last 20 notifications from the last 24 h |

The header has an automatic refresh option and shows when the view was last updated. If one panel fails, the others keep showing their data.

The dashboard is also available in dark theme, which follows the browser preference:

![MonitoringDashboardDark](/img/krill2/monitoring/vue3/dashboard-dark.png)

### Customizing the dashboard

The dashboard menu (the three dots in the header) lets you reorder the panels, hide them, change their width and modify the business impact. These preferences are stored **in each user's browser**, not on the server, so they do not travel between computers. The first time a user enters, the layout of their home page from the previous version is imported.

### Widgets

Monitoring offers two pages designed to be embedded in an iframe on another website. Their routes and parameters are a public contract, already used by customers, and do not change with respect to the previous version.

| Widget | URL | Parameters |
|---|---|---|
| Graph | `/widgets/monitoring/graphs/<graph>/` | `host_name`, `token`; optional `realtime=true`, `start` (for example `1d`), `end` (for example `0m`), `refresh` (seconds) |
| Device | `/widgets/monitoring/device/` | `host_name`, `token` |

The available graphs are `bandwidth`, `txrx` (Tx/Rx in dBm), `upstream`, `downstream` and `qos`. With `realtime=true` the graph is drawn in real time instead of reading the history. If a required parameter is missing or has an invalid value, the widget indicates which one it is.

## Preferences that are remembered

- The layout of the home dashboard and its minimum business impact, in the browser.
- The automatic refresh of each screen, which is enabled or disabled from its header.
- The search, sort and page state of each list, in the URL.
