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

::: tip
You can filter by result type, host and service name, date range and advanced filters. You can also export the displayed list to CSV.
:::

## States and notifications

The selector in the top bar switches between two lists:

- **States**: each state change, with the host, the service, the current and previous state, the state type (soft or hard), the attempt and the check output.
- **Notifications**: each notice generated, with its type, whether any contact was notified and the output.

The notification types are: problem, acknowledged problem, recovery, custom, flapping start and end, and downtime start, end and removal.

::: tip
In *Notifications*, the checkbox in the contacts column indicates whether **any contact was notified**. The view does not show the channel the notice was sent through (email, Slack, mobile...).
:::
