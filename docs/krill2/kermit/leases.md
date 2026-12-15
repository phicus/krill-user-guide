---
title: Kermit | DHCP leases
description: Viewing IPv4 and IPv6 DHCP leases, with filters, period and export.
lang: en-US
prev: index
next: null
tags:
- krill2
- module
- kermit
- reporting
- dhcp
- leases
- ipv4
- ipv6
---
# Kermit | DHCP leases

The **IPv4 DHCP leases** and **IPv6 DHCP leases** lists show one lease per row: which IP or prefix was granted, to which device and customer, and for how long. Both work the same way; only the columns and some filters differ.

## Common features

### Query period

By default, each list shows the leases that **started in the last 24 hours**. The period button (**Last 24 hours** in the screenshots) opens the date picker, with a quick selection (last hour, 6, 12 or 24 hours, 7 or 30 days) and a custom range with start and end date and time. The range applies to the lease start (the `starts__gte` and `starts__lte` filters).

::: tip If the list is empty
On a quiet network, the last day may have no leases. The list then says *No leases* and offers **Show the last 7 days**.
:::

The period is stored in the page address, so the counters and bars on the [Home](/krill2/kermit/index.html) open the list already set to the period they count.

### Search and filters

The top search bar accepts `key:value` filters, and the period appears in it as date filters. The available filters are:

| Filter | What it searches | IPv4 | IPv6 |
| --- | --- | :---: | :---: |
| `leased_address` | Leased IP | Yes | No |
| `address` | IP address (and prefix) | No | Yes |
| `remote_id` | Remote ID | Yes | No |
| `customer__name`, `customer__surname` | Customer name and surname | Yes | Yes |
| `host_name`, `host_type`, `hardware`, `tech` | Host name and type, hardware (MAC) and technology | Yes | Yes |
| `starts__gte`, `starts__lte` | Lease start from / to | Yes | Yes |

In addition, each list has its own quick access, described below.

### Columns, sorting and paging

The column selector, in the corner of the table, shows or hides columns. Lists are sorted by clicking the headers and by default show the most recent leases first. Lease times are shown in hours or, beyond 24, in days.

### Export to CSV

**Export this page to CSV** downloads the rows on screen (the current page), not the whole result. It is disabled if the list is empty.

### Row actions

The data in each row links to other applications:

| Data | What it does |
| --- | --- |
| **Customer** | *Open the customer in ISP*: opens the customer's record. |
| **Hardware** (MAC) | *Find the CPE in ISP*: opens the ISP CPE list filtered by that MAC. IPv4 only. |
| **Host Name** | Opens that CPE in Monitoring. IPv4 only. |

IP addresses also have a button to copy them.

## IPv4 leases

![IPv4 DHCP leases](/img/krill2/kermit/vue3/leases-ipv4.png)

Each row is an IPv4 lease. The columns are:

| Column | What it shows |
| --- | --- |
| **Customer** | Customer name and surname. |
| **Remote ID** | Remote ID of the DHCP request. |
| **Hardware** | Device MAC, with a button to copy it. |
| **Host Name** | Device name. |
| **Lease Time** | Duration of the lease. |
| **Starts** | Start date and time. |
| **Ends** | End date and time. |
| **Lease Address** | Leased IP address, with a button to copy it. |

### Filter by IP

The **Lease Address** field in the toolbar filters by IP: type the address and press **Enter**. The **x** in the field clears the filter.

## IPv6 leases

![IPv6 DHCP leases](/img/krill2/kermit/vue3/leases-ipv6.png)

Each row is an IPv6 lease. The columns are:

| Column | What it shows |
| --- | --- |
| **Customer** | Customer name and surname. |
| **Remote ID** | Remote ID of the DHCP request. |
| **Starts** and **Ends** | Start and end date and time. |
| **DUID** | The device's DHCP identifier. |
| **Interface ID** | Interface identifier. |
| **Address** | IPv6 address, with a button to copy it. |
| **Preferred Lifetime** | Default duration of the lease. |
| **Valid Lifetime** | Time until the address must be renewed. |
| **Prefix** and its lifetimes (**Prefix Preferred Lifetime**, **Prefix Valid Lifetime**) | Delegated prefix data. |

Some columns, such as the prefix ones, sit on the right of the table; scroll it or adjust the visible columns to see them.

### Filters dialog

In IPv6, the filters icon in the toolbar opens a dialog with four fields: **Customer Name**, **Customer Surname**, **Host Name** and **Address**. Accepting the dialog applies the values to the list and keeps the period.
