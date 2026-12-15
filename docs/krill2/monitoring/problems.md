---
title: Monitoring | Problems
description: List of Host and Service problems.
lang: en-US
prev: /krill2/monitoring/alarms
next: /krill2/monitoring/matrix
tags:
- krill2
- module
- monitoring
- problems
---
# Monitoring | Problems

The predefined **Problems** search works like [Alarms](/krill2/monitoring/alarms) (unhandled problems, in hard state and with a business impact of 2 or more), but applied to problems.

![MonitoringProblems](/img/krill2/monitoring/vue3/list-all.png)

::: tip
A problem is anything that is not **UP** for hosts and not **OK** for services.
:::

It is likewise sorted by business impact, so the most important items stay on top, and it can be narrowed with the rest of the filters (state, group, technology, location...).
