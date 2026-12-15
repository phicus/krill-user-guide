---
title: Radius | History
description: Viewing closed PPPoE sessions with filters and date ranges.
lang: en-US
prev: sessions
next: ip-pools
tags:
- krill2
- module
- radius
- pppoe
- history
- sessions
---
# Radius | History

**History** shows the sessions that have already been closed. Use it to find out when and why a subscriber was disconnected, how long a session lasted or which IP they had at a given time.

![Session history](/img/krill2/radius/vue3/history.png)

## The closed sessions list

Each row is a closed session. The columns are:

| Column | What it shows |
| --- | --- |
| **CPE** | CPE name in Krill. Clicking it opens that CPE in Monitoring. |
| **Username** | Username the session was dialled with. |
| **Calling Station ID** | Device identifier, usually its MAC, with a button to copy it. |
| **NAS** | IP of the NAS that served the session. |
| **Framed IP** | IP the session had, with a button to copy it. |
| **Start** | Start date and time. |
| **End** | Closing date and time. If the session has no end date, a *Not finished* warning appears. |
| **Session Time** | Duration of the session. |
| **Terminate cause** | Disconnect cause (for example, `User-Request` or `Lost-Carrier`). |

As in the other lists, the column selector in the corner of the table hides or shows columns and clicking the headers sorts the table. The default order is by username.

::: tip A specific user
From [Sessions](/krill2/radius/sessions.html), clicking a session's username opens that user's history here. So does the username in **Recent disconnects** on the [overview](/krill2/radius/index.html).
:::

## Query period

History can hold a very large number of sessions, so by default it shows only the **last 24 hours**. The period button (**Last 24 hours**, next to the filters) opens the date picker.

![Date range picker](/img/krill2/radius/vue3/history-tiempo.png)

- **Quick Selection**: last hour, 6 hours, 12 hours, 24 hours, 7 days or 30 days.
- **Custom Range**: start and end date and time. The selected range is shown below.
- **Accept** applies the range and **Close** discards it.

The chosen range is applied as a filter on the session **start** (from) and session **end** (to), and it appears in the search bar.

::: warning If a session does not show up
If you look for a session and it does not appear, widen the period: most often it is outside the date range. When there are no results, the list says *No closed sessions. No session matches these filters in this date range.*
:::

## Searching and filtering

It accepts the same filters as [Sessions](/krill2/radius/sessions.html) plus date filters. Type them in the search bar as `key:value`:

| Filter | What it searches |
| --- | --- |
| `username` | Session username |
| `framedipaddress` | Assigned IP |
| `callingstationid` | Device identifier (usually its MAC) |
| `krillcpename` | CPE name in Krill |
| `nasipaddress` | IP of the NAS that served the session |
| `acctstarttime__gte`, `acctstarttime__lte` | Session start from / to |
| `acctstoptime__gte`, `acctstoptime__lte` | Session end from / to |

The filters icon next to the search bar opens a dialog with one field per filter, including the four date ones (**Session start ≥**, **Session start ≤**, **Session end ≥** and **Session end ≤**).

![History filters dialog](/img/krill2/radius/vue3/history-filtros.png)

::: tip Dates in filters
The period picker and the filters dialog edit the same date filters. Choosing a period with the picker replaces any date limits already set.
:::

## Refreshing the list

As in Sessions, the refresh button reloads the list and the auto-refresh menu turns on reloading every 30 seconds (off by default). History is read-only: there are no row actions.
