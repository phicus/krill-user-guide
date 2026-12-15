---
title: Monitoring | Alarms
description: What needs your attention right now.
lang: en-US
prev: /krill2/monitoring/
next: /krill2/monitoring/problems
tags:
- krill2
- module
- monitoring
- alarms
---
# Monitoring | Alarms

Predefined search that shows the most urgent things on your network: devices that are down and services in a critical state that nobody has handled yet. They are sorted from most to least important.

![MonitoringAlarms](/img/krill2/monitoring/vue3/list-all.png)

For something to count as an alarm it must meet three conditions:

- The failure must be **confirmed** (hard state): it has already been checked several times.
- **Nobody has handled it**: neither acknowledged nor in a scheduled downtime.
- It must have a **business impact of 2 or more**.

::: tip
A host is considered an alarm when it is **DOWN** and a service when it is **CRITICAL**. A service in *warning* is not an alarm, but it does appear in [Problems](/krill2/monitoring/problems).
:::

The red number next to Alarms in the menu indicates how many there are right now.

## What you can do

- Switch between viewing **hosts**, **services** or both.
- Group the results by business impact, host, state or service.
- Refine with the search box in the top bar, for example by technology or location. There are examples in [Search and bookmarks](/krill2/monitoring/search).
- Open any row to see the device in its [host page](/krill2/monitoring/host).
