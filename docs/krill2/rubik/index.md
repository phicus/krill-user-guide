---
title: Rubik
description: Management of wholesale services contracted from other operators and their trouble tickets.
lang: en-US
prev: null
next: /krill2/rubik/services
tags:
- krill2
- module
- rubik
- mutualization
- mutualized
- bitstream
- wholesale
---
# Rubik

**Rubik** is the application used to manage the wholesale (*bitstream*) services that the operator contracts from other operators, and the trouble tickets related to those services. From it you check the coverage of an address, create a service, follow its status, run diagnostics and open incidents with the operator that provides the service.

![Rubik overview](/img/krill2/rubik/vue3/dashboard.png)

## Basic concepts

| Concept | What it is |
| --- | --- |
| **Owner** (operator) | The wholesale operator that provides the service. In trouble tickets it is called the **Partner**. |
| **Service** | An access contracted from an owner for a specific customer and address. It has a service profile, a status and, when the owner reports it, a planned installation date. |
| **Trouble ticket** | A fault report sent to the owner. It can be linked to a specific service. Not every owner supports tickets. |
| **Event** | Each record of a change or operation on a service or a ticket: creations, modifications, diagnostics, owner notifications, etc. |
| **Coverage** | The check that the owner can provide service at an address. It is the first step to create a service. |
| **IUA / GESCAL** | Codes that identify an address at the owner. They allow searching coverage directly (see [New service](/krill2/rubik/new-service.html)). |

## Side menu

The menu offers, in this order:

1. **Dashboard**: services and tickets by state, with the latest of each.
2. **Services**, with three entries:
    - **View services**: the [services list](/krill2/rubik/services.html).
    - **New service**: the [creation wizard](/krill2/rubik/new-service.html).
    - **Services kanban**: the [services board](/krill2/rubik/services.html#kanban-view).
3. **Trouble tickets**, with two entries: **View tickets** and **Tickets kanban**. They are described in [Trouble tickets](/krill2/rubik/trouble-tickets.html).
4. [**Events**](/krill2/rubik/events.html): the events history of services and tickets.

## Dashboard

The dashboard, titled **Rubik overview**, shows when it was last updated. The **Refresh** button reloads the data; automatic refresh is optional and comes disabled.

- **Services by state**: one card for each state in which someone has to act (**Acknowledged**, **Pending**, **In progress**, **Held**, **Pending cancellation** and **Failed**), with the number of services. **Held** is highlighted in amber and **Failed** in red. Clicking a card opens the services list filtered by that state.
- **Tickets by state**: the same for tickets (**Submitted**, **Acknowledged**, **In progress**, **Pending** and **Held**, the latter highlighted).
- **Finished**: under each block, a row of labels with the states in which nothing is left to do, and their count: **Cancelled** and **Completed** for services; **Rejected**, **Resolved**, **Closed** and **Cancelled** for tickets. They also open the filtered list.
- **Go to**: shortcuts to the services list, the services kanban, the tickets list, the tickets kanban and the events.
- **Latest services** and **Latest tickets**: the latest five rows of each list, ordered by last update (you can change the order by clicking a column header). Each table has its own filter by owner (or partner) and by state, a reload button, and the **View all services** or **View all tickets** button, which opens the full list with the same filter. The services table includes the **New service** button; the tickets one includes **New ticket**, which only appears if some owner supports tickets.

::: tip Counters and filters
The counters on the cards are global: they count the services and tickets of all owners and do not change with the filters of the tables below.
:::

::: warning Owner settings
If the application cannot load the owner settings, it warns that the owner filters, ticket creation and diagnostics may be incomplete.
:::

## How lists work

The services, tickets and events lists work the same way:

- **Search.** The search field in the toolbar filters the list. The text is applied when you press **Enter** or clear the field. The global search bar in the header also recognises the `owner`, `partner`, `state` and `state_group` filters in `key:value` format.
- **Owner (or partner) and state filters.** They are dropdowns in the toolbar; clear them with the cross of the field.
- **Filters in the URL.** The search, filters, page, number of rows and order are saved in the page address. Copying it shares the same result with a colleague.
- **Columns.** The columns icon in the corner of the table lets you show or hide columns and **Reset columns**. The choice is remembered for each list.
- **Open in a new tab.** The icon at the end of each row opens the service or ticket in another tab.
- **Export.** The **Export** button offers **Export current filtered data** (disabled while there is no search or filter) and **Export all data**. It downloads a CSV file; stay on the screen while it is generated.
- **Errors.** If a list cannot be loaded, it says so with a **Retry** button.
