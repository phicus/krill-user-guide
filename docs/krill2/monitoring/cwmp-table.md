---
title: Monitoring | CWMP table
description: List of TR069 sessions of the network.
lang: en-US
prev: /krill2/monitoring/smart-tree
next: /krill2/monitoring/host-events
tags:
- krill2
- module
- monitoring
- cwmp
- tr069
---
# Monitoring | CWMP table

View that shows the information of the TR069 (CWMP) sessions that Krill has had with the different ONUs/routers of the network.

The table shows the cpeID, the IP address of the TR069 WAN, the manufacturer of the device, the model it identifies itself with, the software version of the device, the session type and the time each session started and ended.

Clicking the left arrow icon of each session expands the detail of the data received for that session.
![MonitoringCWMP](/img/krill2/monitoring/vue3/list-cwmp.png)

::: tip
The table can be filtered by address, manufacturer, model, software version, type and time. In addition, from each row you can go to any host in the list by clicking its name.
:::

Opening the date menu lets you choose the time interval in which to view the sessions.
![MonitoringCWMPTiempo](/img/krill2/monitoring/vue3/list-cwmp-time.png)
