---
title: Monitoring | Matrix
description: List of hosts and services with metrics.
lang: en-US
prev: /krill2/monitoring/problems
next: /krill2/monitoring/host-groups
tags:
- krill2
- module
- monitoring
- matrix
---
# Monitoring | Matrix

Matrix is a comparison table of the elements found, with **one column per metric**, which lets you see at once the registered metrics and the registration or administrative data of the hosts.

Without any search it shows no data: you have to search for something in the top bar or use one of the bookmarks. The screen offers the global bookmarks and the latest searches made.

![MonitoringMatrixEmpty](/img/krill2/monitoring/vue3/list-matrix.png)

Once a search is made, the results table is shown, along with how many elements were found and how long the query took.

From the header you can:

- Switch between **Hosts** and **Services**.
- Choose the visible columns. Some groups load automatically depending on whether the search is for hosts or services, and others are added according to the existing services and metrics.
- Sort by a metric.
- **Export the result to CSV**.
- Enable automatic refresh.

The basic columns are Host/Service, date of the last change and, for hosts only, download/upload bandwidth and IP address.

::: tip
The *Registration* and *Administrative* column groups, which are only shown for hosts, group the OLT or CMTS where the device is registered, the serial number, the MAC, the upload/download profiles, the model and the customer data.
:::

## Bookmarks

Matrix comes with six predefined bookmarks in the side menu; all of them filter by services and sort by business impact. They are described in [Search and bookmarks](/krill2/monitoring/search#matrix-bookmarks).
