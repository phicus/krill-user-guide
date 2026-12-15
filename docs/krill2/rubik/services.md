---
title: Rubik | Services
description: List, kanban board and detail page of Rubik wholesale services.
lang: en-US
prev: /krill2/rubik/
next: /krill2/rubik/new-service
tags:
- krill2
- module
- rubik
- mutualization
- mutualized
- bitstream
- services
- kanban
---
# Rubik | Services

A **service** is a wholesale access contracted from an owner for a customer and an address. This page explains how to find services (list and kanban board), how to review them and what can be done from their detail page. Creating a new service is described in [New service](/krill2/rubik/new-service.html).

## The services list

**Services > View services** opens the list, ordered by default by last update.

![Services list](/img/krill2/rubik/vue3/services.png)

The columns are:

| Column | Content |
| --- | --- |
| **#** | Internal service identifier. |
| **Customer** | Customer name. |
| **Administrative ID** | Identifier of the service at the wholesale operator. |
| **Profile** | Contracted service profile (for example, the speed). |
| **Owner** | The wholesale operator, as a colored label. |
| **State** | Service state. See the [state glossary](#service-states). |
| **Planned installation** | Planned installation date. If the owner has not reported it yet, it shows **Pending**. |
| **Created** and **Updated** | Creation and last modification dates. |

Clicking any cell of a row opens the service page. The icon at the end of the row opens it in a new tab.

### Search and filter

The toolbar offers, from left to right:

- **Export**, with **Export current filtered data** and **Export all data**. The first option is only available if a search or filter is active.
- **Search services**: text search. It is applied when you press **Enter**.
- **Filter by owner** and **Filter by state**: dropdowns that can be combined. Changing a filter takes the list back to the first page.
- **New service**: opens the [creation wizard](/krill2/rubik/new-service.html).
- The reload button (**Reload services**).

Pagination is at the bottom of the table (items-per-page selector and page arrows). As in the other Rubik lists, filters, page and order are saved in the URL and the visible columns are remembered; see [How lists work](/krill2/rubik/#how-lists-work).

::: tip Export
**Export all data** downloads the services without applying any filter, up to a maximum of 1000 rows.
:::

## Kanban view

**Services > Services kanban** shows the same services as a board with one column per state group.

![Services kanban board](/img/krill2/rubik/vue3/services-kanban.png)

| Group | What it groups |
| --- | --- |
| **My tasks** | In the screenshot, services in the Pending and Acknowledged states. |
| **In progress** | In the screenshot, services in the InProgress state. |
| **Incidents** | In the screenshot, services in the Held and Failed states. |
| **Clients** | In the screenshot, services in the Completed state. |
| **Cancelled** | Cancelled or terminated services (a cancelled service, for example, has the `down` state group). |

Each column shows in its header how many services it contains and loads the cards in batches: the **Load more...** button at the bottom adds more. If a group cannot be loaded, the column says so and offers **Retry**; if it is empty, it shows **No services in this group**.

Each card shows:

- The service number and the owner label (hover over it to see the product).
- The customer.
- The administrative ID, the profile, the remote ID and the planned installation, when they exist.
- The service state, the state reported by the owner (if any) and the last update date.
- The three-dot menu (**Actions**), with the actions the owner allows at that moment for the service.

The toolbar is the one of the list (search, owner and state filters, export and **New service**) plus a switch, **Hide empty groups**, that hides the columns without services.

::: tip Filtering from the cards
Clicking the owner label, the state or the owner state of a card applies that value as a filter. The owner state filter appears as a label in the toolbar and is removed with its cross; clicking the label on the card again also removes it.
:::

### Side panel

Clicking a card opens a side panel with a summary of the service, without leaving the board:

- The header with the number, the owner and the product, the update date and an icon (**Open service details**) that opens the full page.
- The state, the owner state and the **Administrative ID** (clicking it copies it to the clipboard).
- The **Update service** button and the **Actions** menu.
- The **Details**, **Trouble tickets** (if the owner supports them and the service has any), **Events history** and **Address** blocks.

## The service page

Opening a service shows its page. The header contains the back arrow, the customer name, the service number, the owner and the state.

![Service page](/img/krill2/rubik/vue3/service-detalle.png)

### Header buttons

| Button | What it is for |
| --- | --- |
| **Edit** | Opens the service edit form. |
| **Update service** | Sends the service to Krill again: creates its CPE if it does not exist or updates it. When finished it notifies **Service update requested**. |
| **Create trouble ticket** | Opens the [new ticket](/krill2/rubik/trouble-tickets.html#create-a-ticket) form with the service already linked. It only appears if the owner supports tickets. |
| Three-dot menu | The actions the owner allows on the service at this moment. |
| Reload (**Reload service**) | Reads the service and its related data again. |

If any related data (events, tickets, CTOs, tags or histories) could not be loaded, the page warns about it with the names of the affected sections and a **Retry** button.

### Service tab

It groups the information in blocks:

| Block | Fields |
| --- | --- |
| **Customer** | **Customer**, **External ID**, **Address**, **Phone** and **Contact info**. |
| **Dates** | **Created**, **Updated** and **Planned** (planned installation). |
| **Service** | **Owner**, **State**, **Owner state**, **State group**, **Service profile**, **Product**, **PPAI**, **Remote ID**, **Internal ID**, **Administrative ID**, **Address UID**, **Order ID** and **Reason**. |
| **Address** | The address the service was created with: postal code, locality, city, state or province, street type and name, number and, if they exist, staircase, level and door. |
| **Available actions** | The actions the owner allows at that moment; they run when clicked. If the service has an associated CPE, it includes a **Go to** link with its internal identifier, which opens the CPE in ISP. |
| **Installation info** and **Other data** | They only appear if the owner has reported data of that type. |

If the owner has not yet confirmed the state of the service, the tab shows the notice **Status pending confirmation by product owner**.

::: tip Actions depend on the owner
The names and number of actions (for example, modify data, confirm or report an incident) are defined by the owner and change with the service state. An action that is not possible in the current state does not appear.
:::

### Edit a service

**Edit** opens the **Edit service** dialog with the service's own form.

1. Modify the necessary fields. While there are unsaved changes, the **Unsaved changes** label appears.
2. Click **Save**. If you need to go back to the original values, use **Discard changes**.
3. When saved, the page reloads and shows **Service saved successfully**.

If you close the dialog with pending changes, the application asks for confirmation before discarding them. If the service has no editable form available, the dialog says so.

### Events tab

Besides this tab, the global [Events](/krill2/rubik/events.html) screen collects the events of all services.

The **Events** tab has two areas:

- A table with the **Action**, **Type**, **User** and **Date** of each service event. Each row can be expanded with **Show details** to review the exchanged data.
- A timeline, **Events history**, with the most recent events first. Each entry is classified in a category and can be expanded with **Show detail** to see which fields changed (deleted values are marked **cleared**).

The timeline categories are: **Service creation**, **Data update**, **Modification**, **Cancellation**, **Diagnostic**, **Action**, **Activation proposal**, **Owner notification**, **Automatic sync**, **Ordering error** and **Event** (anything else). When an operation fails it is marked as **Owner communication error**, **Rejected by the owner** or **Error**.

### Diagnostics tab

It appears when the owner has diagnostics or actions configured for the service.

- The left column lists the **Available diagnostics** (queries, such as a configuration test or the optical signal) and the **Available actions** (operations that act on the customer's equipment). If there are none, it says **None available**.
- When you choose one, the panel on the right asks for confirmation: **Run diagnostic** or **Run action**. If it needs data the service does not have, it first shows a form that is submitted with **Send**.
- Actions also show a notice that they will be executed on the service right away and ask you to check that it is the right one.
- The result appears with the **Success** or **Error** label, the launch time (**Launched at**) and the **Run again** button. For actions, running again asks for confirmation again.
- Clicking **Available diagnostics** or **Available actions** opens their history (**Diagnostics history** or **Actions history**), with **Type**, **User**, **State**, **Message** and **Date**.

::: warning Actions on the customer's equipment
Actions act on the customer's real equipment. Check the service before confirming.
:::

### Other tabs

These tabs only appear if there is data to show:

- **Trouble tickets**: the tickets linked to the service (if the owner supports them), with the same columns as the [tickets list](/krill2/rubik/trouble-tickets.html).
- **CTOs**: **CTO code**, **Owner** and **Created** of the CTOs associated with the service.
- **Tags**: **Name** and **Value** of the service tags.

## Service states

The service states are the following. In lists, the board and detail pages the state is shown as returned by the system (in English, for example `InProgress`); on the dashboard it is translated.

| State (dashboard) | Value in lists and detail pages | Notes |
| --- | --- | --- |
| **Acknowledged** | `Acknowledged` | State in which someone has to act; orange. |
| **Pending** | `Pending` | State in which someone has to act; orange. |
| **In progress** | `InProgress` | State in which someone has to act; blue. |
| **Held** | `Held` | Needs attention; red, and amber card on the dashboard. |
| **Pending cancellation** | `PendingCancellation` | State in which someone has to act; orange. |
| **Failed** | `Failed` | Treated as an incident; red, and red card on the dashboard. |
| **Cancelled** | `Cancelled` | Finished state; red. |
| **Completed** | `Completed` | Finished state; green. |

::: tip Exact meaning
The detailed meaning of each state depends on the owner's process. Besides the service state, the page shows the **Owner state**, the one reported by the owner itself.
:::
