---
title: Monitoring
description: What fails in your network, where and since when.
lang: en-US
prev: null
next: /krill2/monitoring/alarms
tags:
- krill2
- module
- monitoring
---
# Monitoring

Monitoring tells you what fails in your network, where and since when, and lets you act from the same screen.

It works with two ideas: a **host** is a monitored device (a customer router, an OLT, a switch...) and a **service** is a check on that host (whether it responds, what signal it receives...).


## Where to go

From the side menu, you can access different areas:

| I want to... | Go to... |
|---|---|
| Know what is urgent | [Alarms](/krill2/monitoring/alarms) and [Problems](/krill2/monitoring/problems) |
| See which groups of devices are failing | [Host groups](/krill2/monitoring/host-groups) |
| See which areas have problems | [Sonar](/krill2/monitoring/sonar) |
| See the devices on a map | [Worldmap](/krill2/monitoring/worldmap) |
| See how they connect to each other | [Smart Tree](/krill2/monitoring/smart-tree) |
| Compare devices and metrics | [Matrix](/krill2/monitoring/matrix) |
| See the ONUs pending provisioning | [Unprovisioned ONUs](/krill2/monitoring/unprovisioned-onus) |
| See the status of the ONUs of a PON | [PONs Status](/krill2/monitoring/pon-status) |
| Review a device in depth | [Host](/krill2/monitoring/host) or [CPE](/krill2/monitoring/cpe) |
| Know what happened and when | [History](/krill2/monitoring/history) |

Almost all screens use the **search box in the top bar** ([how to use it](/krill2/monitoring/search)). What you search for is kept in the page address (URL), so copying the link shares exactly what you are seeing.

## The home page

It summarizes the network in five panels:

- **Network Summary**: how many hosts and services there are in each state.
- **Host Problems** and **Service Problems**: what remains unattended, most important first.
- **History Problems**: the latest state changes.
- **Last Notifications**: the latest notices sent.

At the top you can choose the **minimum business impact**, from 0 (*None*) to 5 (*Critical*): the higher it is, the more important the device is for your service. With a 3, you will only see items with impact 3 or more. The **automatic refresh** switch is also there.

The three-dot menu lets you reorder the panels, hide them or change their width. It is saved in your browser, not for everyone else.


![MonitoringDashboard](/img/krill2/monitoring/vue3/dashboard-light.png)
