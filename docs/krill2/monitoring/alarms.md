---
title: Monitoring | Alarms
description: List of Host and Service alarms.
lang: en-US
prev: /krill2/monitoring/
next: /krill2/monitoring/problems
tags:
- krill2
- module
- monitoring
- alarms
---
# Monitoring | Alarms and All resources

**All resources** is the general list of hosts and services that meet the filter in the top bar. It includes filters by state, business impact, host and service groups, technology, realm, location, locality, city and model.

![MonitoringAll](/img/krill2/monitoring/vue3/list-all.png)

The **Alarms** and **Problems** quick searches, which hang from *All resources* in the menu, start from this same list and sort by business impact.

## Alarms

Alarms are the **unhandled alarms in hard state with a business impact of 2 or more**: what requires attention and nobody has acknowledged yet. The red counter in the menu indicates how many there are.

They can be refined with the rest of the filters; see [Search and bookmarks](/krill2/monitoring/search).

::: tip
A problem stops being an alarm when it is **acknowledged** or enters a **scheduled downtime**; it becomes *handled*. Both actions are done from the [host page](/krill2/monitoring/host).
:::
