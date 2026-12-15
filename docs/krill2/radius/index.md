---
title: Radius
description: Online PPPoE sessions, closed session history and IP pool status.
lang: en-US
prev: null
next: sessions
tags:
- krill2
- module
- radius
- oratio
- pppoe
- sessions
- pools
- ips
---
# Radius

**Radius** is the application where you see who is connected right now, disconnect sessions and check that the IP address pools are not running out. Internally it is known as **Oratio**, and in the application launcher it appears as **Radius**.

![Radius overview](/img/krill2/radius/vue3/dashboard.png)

::: tip Screenshots
The screenshots in this guide were taken with the English interface and test data. The labels are the ones quoted in the text.
:::

## Basic concepts

| Concept | What it is |
| --- | --- |
| **Session** | A subscriber's PPPoE connection. It is *online* while it is active and moves to the history once it is closed. |
| **NAS** | The network device (concentrator) serving the session. Each session shows its IP. |
| **Framed IP** | The IP address Radius has granted to the session. |
| **Calling Station ID** | Identifies the subscriber's device, usually its MAC. |
| **IP pool** | A set of IP addresses from which Radius hands out addresses to sessions. |

## Side menu

The menu offers, in this order:

1. **Radius**: the overview described below.
2. [**Sessions**](/krill2/radius/sessions.html): the online sessions, to inspect and disconnect them.
3. [**History**](/krill2/radius/history.html): sessions that are already closed.
4. [**IP Pools**](/krill2/radius/ip-pools.html): statistics and addresses of each pool.

## Overview

The Radius home screen shows a shortcut to each section of the menu (**Menu Shortcuts**): [Sessions](/krill2/radius/sessions.html), [History](/krill2/radius/history.html) and [IP Pools](/krill2/radius/ip-pools.html).

## How lists work

The Radius lists (Sessions, History and IP Pools) share several features:

- **Search and filters.** The top bar accepts `key:value` filters, and the filters icon next to it opens a dialog with one field per filter.
- **Filters in the URL.** The page, number of rows, sort order and filters are stored in the page address. Copying it shares the same result with a colleague.
- **Columns.** The column selector, in the corner of the table, shows or hides columns.
- **Refresh.** The refresh button reloads the list and the indicator in the header shows when it was last updated. The auto-refresh menu lets you turn it on; it is off by default.
- **Copying values.** IPs and Calling Station IDs have a button to copy them.
