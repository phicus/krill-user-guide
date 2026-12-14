---
title: Monitoring | History
description: History of state changes and notifications sent.
lang: en-US
prev: /krill2/monitoring/host-events
next: /krill2/monitoring/host
tags:
- krill2
- module
- monitoring
- history
---
# Monitoring | History

A record of what has happened on the network: the **state changes** of hosts and services, or the **notifications** Icinga has generated for them, within a date range.

![MonitoringHistory](/img/krill2/monitoring/vue3/list-history.png)

## States and notifications

The selector in the top bar switches between two lists:

- **States**: each state change, with the host, the service, the current and previous state, the state type (*soft* or *hard*), the attempt and the check output.
- **Notifications**: each notice generated, with its type, whether any contact was notified and the output.

The notification types are: problem, acknowledgement, recovery, custom, flapping start and end, and downtime start, end and removal.

::: tip
In *Notifications*, the checkbox in the contacts column tells you whether **any contact was notified**. The view does not show the channel the notice was sent through (email, Slack, mobile…).
:::

## Filters

- **Result type**: all, hosts only or services only.
- **Host and service name**: search boxes in the bar, disabled when the result type does not apply.
- **Date range**: from the selector on the right. If there are no results, an option to extend to the last week is offered.
- **Advanced filters**: state, last *hard* state, business impact and host groups.

## Export

The **Export to CSV** button downloads the list being viewed (states or notifications) with the same columns as the table.
