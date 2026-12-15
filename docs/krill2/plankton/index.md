---
title: Plankton
description: "GPON services lifecycle: what has been provisioned on each ONU and what has happened to it."
lang: en-US
prev: null
next: /krill2/plankton/services
tags:
- krill2
- module
- plankton
- gpon
- services
---
# Plankton

**Plankton** manages the lifecycle of GPON services: what has been provisioned on each ONU and what has happened to it. For each service you can see its data and the history of provisioning events, and run diagnostic tests on the OLT.

The side menu has two entries:

| Entry | What it shows |
| --- | --- |
| **Plankton** (home) | How many services are in each state. This page. |
| [**GPON services**](/krill2/plankton/services.html) | The list of services, each service's page and the diagnostics. |

## Service states

A service can be in one of these states: **Active**, **Pending**, **Feasibility checked**, **Inactive** or **Terminated**. Diagnostics can only be run on **Active** services.

## The home screen

Under the **GPON services** title you can see when the data was last updated. **Refresh** reloads it and the icon on the right turns automatic refresh on.

### Services by state

A row of counters shows the number of services: **All services**, **Active**, **Pending**, **Feasibility checked** and **Inactive**. Each counter is a shortcut to the services list already filtered by that state. **Terminated** services (under **Finished**) appear as a tag below the counters, which also opens the filtered list.

### Share by state

A doughnut chart, **Share by state**, shows what proportion of the total each state represents. **View all** opens the full list. If there are no services yet, a message says so.

If a part of the dashboard cannot be loaded, its counter shows **Unavailable** and the header warns how many parts failed; the affected panel has a **Retry** button. At the bottom, **Go to** offers a shortcut to **GPON services**.
