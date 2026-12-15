---
title: Rubik | Trouble tickets
description: List, kanban, creation and follow-up of trouble tickets with wholesale operators.
lang: en-US
prev: /krill2/rubik/new-service
next: /krill2/rubik/events
tags:
- krill2
- module
- rubik
- mutualized
- tickets
- incidents
- bitstream
- kanban
---
# Rubik | Trouble tickets

**Trouble tickets** let you report a fault to the owner, which in this context is called the **Partner**. A ticket can be linked to a specific service or opened in a general way. Not every owner supports tickets: the **New ticket** button only appears if at least one does.

## The tickets list

**Trouble tickets > View tickets** opens the list, ordered by default by last update.

![Tickets list](/img/krill2/rubik/vue3/tickets.png)

> The screenshot shows the list without tickets (**No trouble tickets**, with the text *Nothing matches these filters.*), so only the toolbar and the table headers are visible.

The columns are:

| Column | Content |
| --- | --- |
| **#** | Internal ticket identifier. |
| **IUA** | Identifier of the address or affected object at the owner. |
| **Customer** and **Address** | Customer and address UID of the linked service. They cannot be sorted. |
| **Partner** | The wholesale operator, as a colored label. |
| **State** | Ticket state. See the [state glossary](#ticket-states). |
| **Priority** | **High**, **Medium**, **Low** or **No priority**. |
| **Type** and **Symptom** | Typification of the incident. |
| **Created** and **Updated** | Creation and last modification dates. |

The toolbar offers **Export** (**Export current filtered data** and **Export all data**), **Search tickets**, **Filter by partner**, **Filter by state**, **New ticket** and the reload button. They work as in the [services list](/krill2/rubik/services.html#search-and-filter).

::: tip Tickets awaiting a reply
A ticket whose last comment is awaiting our reply is marked with a comment icon next to its number and its row is shown in bold. Hovering over the icon (**Last comment awaiting our reply**) shows who wrote the comment, when and the text.
:::

The three-dot icon at the end of the row is the ticket actions menu and the next icon opens it in a new tab. Clicking any cell opens the ticket page.

::: tip Export data
The exported file includes, besides the list columns, the time the ticket has spent in the **In Progress**, **Resolved** and **Pending** states (in days) and the **Close Out Type**.
:::

## Kanban view

**Trouble tickets > Tickets kanban** shows the tickets as a board with five columns: **Review**, **Working**, **Waiting**, **Closed** and **Cancelled**.

![Tickets kanban board](/img/krill2/rubik/vue3/tickets-kanban.png)

> The screenshot corresponds to an environment without tickets: all columns show **No tickets in this group**.

It works like the [services kanban](/krill2/rubik/services.html#kanban-view): counter per column, **Load more**, **Retry** if a group does not load, filters, export and the **Hide empty groups** switch. Each card shows the ticket number, the partner, the IUA, the customer, the linked service, the administrative ID, the type, part of the description, the state, the severity and the update date; also the awaiting-reply icon and the actions menu. Clicking the partner or the state of a card filters by that value.

Clicking a card opens a side panel with the subject, the ticket data, the comments and the box to write a new one. The **Open ticket details** icon opens the full page.

## Create a ticket

Click **New ticket** (in the list, the kanban or the dashboard) to open the **New trouble ticket** dialog.

::: tip From a service
The ticket can also be created from the [service page](/krill2/rubik/services.html#header-buttons) or from the [new service wizard](/krill2/rubik/new-service.html#create-a-ticket-if-something-fails). In those cases the partner is already chosen and, from the service page, the ticket is linked to the service.
:::

| Field | What it is for |
| --- | --- |
| **Partner** (required) | The owner the ticket is addressed to. If there is only one, it comes chosen. |
| **Priority** | **High**, **Medium** or **Low**. Low by default. |
| **Number of customers affected** | A whole number, 0 or more. |
| **Ticket type** and **Symptom** (required) | The typification of the incident. Depending on the partner, they are lists with the owner's options or free fields. |
| **Trouble description** (required) | Summary of the problem. Maximum 1000 characters. |
| **Comments** | Additional information. Maximum 4000 characters. |
| **Attachments** | Up to five images, with the **+** button (**Add image**). They are reduced in size before being sent and can be removed with **Remove image**. If images are attached, the comment is required. |

When the partner has a catalog of types, two buttons appear next to the type and symptom fields: **Locate ticket type codes**, which opens a guided finder (**Service**, **Type**, **Typification**, **Problem** and **Symptom**, with the **Select** button), and **Reset ticket type codes**.

When finished click **Create**. The application notifies **The ticket was created successfully** and refreshes the list. If it fails, the dialog stays open with the data typed so you can correct it.

## The ticket page

Clicking a ticket opens its page, with the customer as title, the ticket number and its administrative ID. On the right of the header are the actions menu, the creation and update dates and the reload button. It has two tabs: **Ticket** and **Events**.

### Ticket tab

- The **Subject**, which is the trouble description.
- A row of data with the partner, the state and the following indicators: a **Service** link to the linked service (**Go to service**); the **Administrative ID** and the **IUA**, which are copied to the clipboard when clicked; the **Severity**; the **Affected customers**, colored according to their number; and other data such as the **Trouble type** or the **Scope**, when they exist.
- The **Comments**: a timeline with the ticket comments and the events of its life cycle. Entries are classified as **Ticket creation**, **Modification**, **Comment**, **Cancellation**, **Closing**, **Additional information requested** or **Event**. Each one can be expanded with **Show detail**, which shows the fields that changed (**State**, **Partner state**, **Administrative ID**, **Scope**, **Severity**, **Trouble type**, **Description** and **Affected customers**). Rejected operations are marked as **Rejected by the partner**, **Invalid request** or **Error**.
- The **New comment** box, with the attach button (**Attach file**, up to five) and, below, one button for each action the owner allows in the current state of the ticket.

The possible comment actions are these; at any moment only those that correspond to the state of the ticket are offered:

| Action | What it is for |
| --- | --- |
| **Request information** | Asks the owner for more data. |
| **Send requested information** | Answers an information request from the owner. |
| **Send information (not requested)** | Provides information the owner has not asked for. |
| **Request resolution** | Asks the owner to mark the ticket as resolved. |
| **Accept resolution** and **Reject resolution** | Answer a resolution proposed by the owner. |
| **Request cancellation** | Asks to cancel the ticket. |
| **Accept cancellation** and **Reject cancellation** | Answer a cancellation proposed by the owner. |
| **Close under warranty** | Closes the ticket under warranty. |
| **Close/Cancel ticket** | Closes or cancels the ticket. |

If no action is available, the comment box says **No actions are available to comment on this ticket in its current state** and is disabled. When a comment is sent, **Comment sent successfully** appears.

### Events tab

It shows a table with the ticket events and, beside it, the **Events history** as a timeline with the most recent first. If the ticket has no events yet, it says so.

## Ticket states

| State (dashboard) | Value in lists and detail pages | Notes |
| --- | --- | --- |
| **Submitted** | `Submitted` | State in which someone has to act; blue. |
| **Acknowledged** | `Acknowledged` | State in which someone has to act; green. |
| **In progress** | `InProgress` | State in which someone has to act; blue. |
| **Pending** | `Pending` | State in which someone has to act; orange. |
| **Held** | `Held` | Highlighted on the dashboard: waiting on us; orange. |
| **Rejected** | `Rejected` | Finished state; red. |
| **Resolved** | `Resolved` | Finished state; green. |
| **Closed** | `Closed` | Finished state; grey. |
| **Cancelled** | `Cancelled` | Finished state; red. |

::: tip Exact meaning
As with services, the detail of each state depends on the owner's process. The state is shown as returned by the system in lists, board and detail pages, and as a label on the dashboard.
:::
