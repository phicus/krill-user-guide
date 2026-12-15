---
title: Monitoring | Worldmap
description: World map with the position of the various network devices.
lang: en-US
prev: /krill2/monitoring/pon-status
next: /krill2/monitoring/smart-tree
tags:
- krill2
- module
- monitoring
- worldmap
---
# Monitoring | Worldmap

The hosts of the filter positioned on a map. Depending on their state, they are painted in one color or another.

![MonitoringWorldmap](/img/krill2/monitoring/vue3/list-worldmap.png)

When opened without a search, the map shows only the devices of the core group with a business impact of 2 or more, resulting in the main devices of the network.

::: tip
If the search returns more results than the limit, only the first ones are drawn and a notice says that you must narrow the filter. Hosts without coordinates are counted separately.
:::

Map options:

- Show the customer data.
- Show the host name.
- Fit the zoom to the markers / automatic zoom.
- Center on the user's position.
- Show or hide the NAPs.
