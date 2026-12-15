---
title: Monitoring | Host groups
description: List of devices grouped by host type with a summary of the states of each one.
lang: en-US
prev: /krill2/monitoring/matrix
next: /krill2/monitoring/sonar
tags:
- krill2
- module
- monitoring
- host-groups
---
# Monitoring | Host groups

Each Icinga group with its **count of hosts by state**. There is a search box to locate a specific group.

![MonitoringHostGroups](/img/krill2/monitoring/vue3/list-host-groups.png)

Each type of host is separated into groups and, based on its state, painted in a color.

::: tip
The different states by color are:

   - Green: they are fine/reachable
   - Red: they have some problem/are down
   - Orange: some service is in alarm
   - Blue: the device has not been checked and is in an unknown state
   - Purple: the service or host it refers to is unreachable

All colors can appear more faded, indicating that those devices or services are handled through an ACK or a Downtime.
:::


Each number links to [All resources](/krill2/monitoring/alarms) or to [Matrix](/krill2/monitoring/matrix) already filtered by that group and state, so it is a good starting point to answer "how many OLTs are down?".
