---
title: Monitoring | PONs Status
description: Real-time status of the ONUs of each PON, browsing the OLT → PON tree.
lang: en-US
prev: /krill2/monitoring/unprovisioned-onus
next: /krill2/monitoring/worldmap
tags:
- krill2
- module
- monitoring
- pon
- onus
---
# Monitoring | PONs Status

Queries the status of the ONUs of a given PON **in real time**, browsing the OLT tree.

![MonitoringPonStatus](/img/krill2/monitoring/vue3/list-pon-status.png)

## How to use it

1. In the tree on the left, find the **OLT** (there is a search box above the tree) and expand it.
2. Pick one of its **PONs**. If the PON has a check output, it is shown next to the title.
3. The table with its ONUs appears on the right. The data is requested from the device at that moment; it is not a history.

The selection is kept in the page address (`olt` and `pon`), so the link can be shared.

## What the table shows

ONU ID, model, serial number, name, state, registration state, last connection and disconnection date, and the **Dnrx** and **Uptx** levels. From each row you can go to the CPE page.

Above the table there are two buttons: one opens the **OLT** page and the other the **PON service** page.

## Refresh

The table has a refresh button and a configurable auto refresh.

::: tip
CPE, OLT and PON service pages link to this screen. In that case **only the table of that PON** is opened, without the tree.
:::
