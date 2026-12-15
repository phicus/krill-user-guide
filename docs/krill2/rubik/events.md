---
title: Rubik | Events
description: Rubik services and tickets events history for a date range.
lang: en-US
prev: /krill2/rubik/trouble-tickets
next: null
tags:
- krill2
- module
- rubik
- mutualized
- bitstream
- events
- history
---
# Rubik | Events

**Events** is the history of everything that has happened in services or trouble tickets: creations, modifications, cancellations, owner notifications, automatic syncs, etc. It is useful to audit who did what and when, and to locate failed operations. Each service and each ticket also has its own events tab on its page.

![Services events](/img/krill2/rubik/vue3/events.png)

## Choosing what is shown

The top bar lets you narrow the list:

- **Services** and **Tickets**: switch between service events and ticket events. Each view remembers its own order.
- **Filter by owner**: limits the list to one owner. Clear it with the cross of the field.
- **Date range**: the label on the right (by default, **Last 7 days**) opens the date picker.
- The reload button refreshes the list and the columns icon lets you show or hide columns.

### The date range picker

![Date range picker](/img/krill2/rubik/vue3/events-tiempo.png)

The **Select Date Range** dialog offers two ways to choose the period:

- **Quick Selection**: **Last hour**, **Last 6 hours**, **Last 12 hours**, **Last 24 hours**, **Last 7 days** and **Last 30 days**.
- **Custom Range**: **Start Date & Time** and **End Date & Time**. The **Selected Range** section summarises the chosen period.

Click **Accept** to apply the range or **Close** to discard it. If the start date is not before the end date, the picker warns that the range is not valid. If the range contains no events, the list shows **No events in this date range.**

## Columns

| View | Columns |
| --- | --- |
| **Services** | **Owner**, **Service**, **Type**, **Date** and **User**. |
| **Tickets** | **Partner**, **Ticket**, **Type**, **Date** and **User**. |

- **Service** and **Ticket** are buttons that open the corresponding page.
- **Type** is the operation name, for example `CHECK-INPROGRESS`, `OWNER-NOTIFICATION-PATCH`, `ISP-MODIFY`, `ISP-CANCEL`, `SERVICE-CREATE` or `SERVICE-PARTIAL_UPDATE`.
- **User** is who launched the operation. Automatic operations appear with the user of the process that ran them (for example, `rubik-sync` in the screenshot).
- Each row expands with the arrow in the first column, or by clicking it, and shows the rest of the event data in JSON format.

The list is ordered by default by date, most recent first, and is paginated at the bottom of the table.
