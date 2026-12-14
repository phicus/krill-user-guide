---
title: Monitoring | Host page
description: Technical page of the Host
lang: en-US
prev: /krill2/monitoring/history
next: /krill2/monitoring/cpe
tags:
- krill2
- module
- monitoring
- host
- services
---
# Monitoring | Host page

[[toc]]

The host page is the main element of host monitoring in Krill. It is generated for each network device or server (for CPEs there is a [specific page](/krill2/monitoring/cpe)) and opens from any list.

It gathers the information obtained by the Krill services, in real time and with the history of those that are recorded.

![MonitoringHost](/img/krill2/monitoring/vue3/host-overview.png)

A **tab bar** gives access to each aspect of the host; tabs with no content for that host are hidden or disabled. The header shows the name, the device type and its state, and on the right:

- The **business impact** rating (stars).
- The **automatic refresh** switch: the page refreshes itself periodically and it can be disabled from here.
- The **Actions** menu.

## Actions

From the **Actions** dropdown the actions on that device are performed:

- **Recheck**: checks the state of the host and its services right now.
- **Acknowledge**: *acknowledges* the problem, marking it as seen so it no longer counts as pending.
- **Schedule a downtime**: schedules a *downtime*, a period in which the host is not watched for alarm purposes.

Depending on the device type, others are added, such as reboot, provision/unprovision or reconfigure. A problem that is acknowledged or inside a downtime becomes *handled* and stops counting as an [alarm](/krill2/monitoring/alarms).

## Host monitor

This is the initial tab (*OLT Monitor* in the image; *CPE Monitor* on a CPE). It is organized in blocks; only those that apply to that type of host appear.

**Technical data.** Model, location and the device identifiers it has defined: *Remote ID*, *DSN*, MAC, WAN MAC, MTA MAC and PPPoE user. The serial number has a button to switch between hexadecimal and ASCII. If the host has additional information, it is shown here.

**Registration** (CPEs only). Where the device is registered: the OLT, the PON and the ONU ID, together with the registration state, tags, expiration date and uptime.
- The menu next to the OLT links to its page, to the [Matrix](/krill2/monitoring/matrix), to the [Smart Tree](/krill2/monitoring/smart-tree) of that OLT and to the [PON status](/krill2/monitoring/pon-status).
- Clicking the PON directly opens the status of its ONUs.
- Clicking a registration state opens the *All* list of the hosts with that same state.

**IPs.** All the addresses of the device, each with its type and origin (for example, DHCP or CWMP). From the menu of each IP you can open it in another tab or copy it.

**Phones** (CPEs only). The POTS ports with their number, whether they have a PBX extension and whether they have voicemail. A button opens the calls of that phone in the CDR table.

**LiveStatus Timeline.** A timeline with the state of each service and its last output message, along with the most important events (IPs, provisioning…). You can filter by service, change the date range and enable zoom. Two buttons open the full detail of the **logs** (state changes, with a search box) and of the **events** (with their data).

**Real-time charts.** Bandwidth, Tx/Rx and QoS, when the device offers those metrics.

For the list of usual services of each technology, see the [CPE page](/krill2/monitoring/cpe#service-timeline).

## Services

Detail of the host's services. On the left, the list with their state and a search box; on the right, the chosen service with three tabs:

![MonitoringHostServices](/img/krill2/monitoring/vue3/service-overview.png)

- **Information**: since when it has been in that state, the output of the last check, when the last and next ones were, the check command, its duration, the interval and the maximum attempts, and the metrics (*Performance Data*) when there are any. From here you can **acknowledge** the service, **schedule a downtime** or **relaunch the check**.
- **Graphs**: graphs of the service's metrics.
- **History**: state changes of the service.

## Graphs

Graph of the bandwidth and of any other metric of the host, with history and date selection. There is a graph search box and you can switch between host and services.

## History

State changes and notifications sent for the host. A switch shows or hides the notifications and the range can be extended by loading more days.

![MonitoringHostHistory](/img/krill2/monitoring/vue3/host-history.png)

## Other tabs

They appear only when the host type offers them:

- **Administrative**: administrative part of the customer (name, address, position on the map) and the host's **notes**.
- **Technology**: technical information of the host and lists of *service ports* and WANs obtained from provisioning and from the ACS.
- **Device**: the installed device and its ports, with the *Info* and *Lan Devices* tabs.
- **Diagnostics**: diagnostic tests on the devices that allow them; otherwise, it indicates that the host cannot launch them.
- **Extra actions**: additional actions configured for the host.

![MonitoringHostDevice](/img/krill2/monitoring/vue3/host-device.png)
