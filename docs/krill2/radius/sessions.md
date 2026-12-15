---
title: Radius | Sessions
description: Viewing online and duplicated PPPoE sessions, filters and disconnecting sessions.
lang: en-US
prev: index
next: history
tags:
- krill2
- module
- radius
- pppoe
- sessions
- disconnect
---
# Radius | Sessions

**Sessions** shows the active RADIUS sessions, that is, the subscribers who are connected right now. From here you can locate a subscriber and disconnect their session.

![Sessions list](/img/krill2/radius/vue3/sessions.png)

## The sessions list

Each row is a session. The columns are:

| Column | What it shows |
| --- | --- |
| **CPE** | CPE name in Krill. Clicking it opens that CPE in Monitoring. |
| **Username** | Username the session was dialled with. Clicking it opens the [History](/krill2/radius/history.html) with that user's closed sessions. |
| **Calling Station ID** | Device identifier, usually its MAC, with a button to copy it. |
| **NAS** | IP of the NAS serving the session. |
| **Framed IP** | IP granted to the session, with a button to copy it. |
| **Start** | Date and time the session started. |
| **Actions** | The row's **Disconnect…** button. |

The column selector, in the right corner of the table header, shows or hides columns. Click a column header to sort; the default order is by username.

::: warning Start date with a warning
If a session's start date appears in bold with a warning triangle (*The NAS date is probably wrong*), the NAS clock is more than 5 minutes ahead and the session appears to have started in the future. Check the NAS time.
:::

## Session views

The toolbar button (by default **Online Sessions**) changes which sessions the list shows:

| View | What it shows |
| --- | --- |
| **Online Sessions** | The active sessions. This is the default view. |
| **Duplicated Sessions** | Sessions repeated by username. |
| **Duplicated IP Address** | Sessions sharing the same IP. |
| **Calling Station ID** | Sessions sharing the same Calling Station ID. |

The chosen view is stored in the page address.

## Searching and filtering sessions

Filters apply on top of the chosen view. There are two ways to use them.

### Search bar

The search field in the top bar accepts `key:value` filters:

| Filter | What it searches |
| --- | --- |
| `username` | Session username |
| `framedipaddress` | Assigned IP |
| `callingstationid` | Device identifier (usually its MAC) |
| `krillcpename` | CPE name in Krill |
| `nasipaddress` | IP of the NAS serving the session |

### Filters dialog

The filters icon next to the search bar opens a dialog with one field per filter: username, IP address, Calling Station ID, CPE and NAS. **Search** applies the values and **Clear filters** removes them.

![Session filters dialog](/img/krill2/radius/vue3/sessions-filtros.png)

## Refreshing the list

The **Updated … ago** indicator shows when the data was loaded. The refresh button reloads the list, and the auto-refresh icon menu turns on periodic reloading (every 30 seconds). It is off by default and pauses while the browser tab is not visible.

## Disconnecting sessions

Disconnecting a session cuts the subscriber's connection: they lose service until their device connects again.

### Disconnect one session

1. Find the session with the search bar or the filters.
2. Click **Disconnect…** in the row's **Actions** column.
3. In the **Disconnect …?** dialog, read the notice (*The subscriber loses the connection until their device connects again*).
4. Click **Disconnect** to confirm or **Cancel** to back out.

### Disconnect several sessions

1. Tick the checkboxes of the sessions, or the header one to select all on the page.
2. Click **Disconnect selected…**, which appears once something is selected.
3. The confirmation dialog lists the affected sessions. Click **Disconnect**.

When it finishes, the application shows a single notice with the result: *N sessions disconnected* or, if any failed, *X of Y sessions could not be disconnected* followed by the reason.

::: tip What happens next
Disconnected sessions leave the **Online Sessions** view right away and are removed from the selection; the ones that failed stay selected so you can retry. One second later the list reloads to reflect the real state, since the NAS takes a moment to close the session record.
:::

::: warning Disconnecting does not block the subscriber
Disconnecting only closes the current session: the subscriber loses the connection until their device connects again, which can happen as soon as it tries.
:::
