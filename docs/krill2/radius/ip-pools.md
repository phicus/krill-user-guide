---
title: Radius | IP Pools
description: Statistics and addresses of Radius IP pools, with exhaustion warnings.
lang: en-US
prev: history
next: null
tags:
- krill2
- module
- radius
- pools
- ips
---
# Radius | IP Pools

**IP Pools** lets you check how many addresses of each pool are in use and which ones they are, so you can spot a pool running out in time. It covers pools of private, public and NAT IPs.

![IP Pools](/img/krill2/radius/vue3/ip-pools.png)

## Choosing a pool

The **Select pool** selector in the toolbar chooses which pool you are looking at. On entry, the first pool opens, or the one the link points to (for example, the one you click on the [overview](/krill2/radius/index.html)). The chosen pool is stored in the page address.

If there are no pools, the screen says *No IP pools availables*.

## Address list

The table shows the pool's assigned addresses:

| Column | What it shows |
| --- | --- |
| **Framed IP** | IP address, with a button to copy it. |
| **NAS** | IP of the NAS it was granted to. |
| **Username** | User holding the address. |
| **Expiry Time** | Date and time until which the lease is valid. |
| **Calling Station ID** | Device identifier, usually its MAC. |

Click the headers to sort (by IP by default); the column selector hides columns.

::: tip Expired addresses
Rows whose lease has expired (or has no expiry date) are dimmed and show a red triangle (*IP address has expired*) next to the date.
:::

If the pool has no assigned addresses, the list says *No addresses in this pool*.

## Statistics

The **Stats** panel on the side summarises the chosen pool with a doughnut chart and three figures:

| Figure | Meaning |
| --- | --- |
| **Used** | Addresses in use. |
| **Free** | Free addresses and their percentage of the total. |
| **Total** | Total addresses in the pool. |

### Exhaustion warnings

A notice appears above the chart when few free addresses remain:

| Notice | When |
| --- | --- |
| **Warning** (yellow) | Less than 15 % free addresses. |
| **Critical** (red) | Less than 5 % free addresses. |

These are the same thresholds the [overview](/krill2/radius/index.html) uses, so both screens always agree on which pools are at risk.

## Refreshing

The refresh button reloads the list and the statistics, and the auto-refresh menu turns on periodic reloading (off by default). This screen has no filter search and is read-only.
