---
title: PBX | CDRs
description: "Call log (CDRs) of Krill's telephony: browsing, filters and automatic refresh."
lang: en-US
prev: /krill2/pbx/pbxs
next: /krill2/pbx/holidays
tags:
- krill2
- module
- pbx
- cdrs
- calls
---
# PBX | CDRs

A **CDR** (*call detail record*) is the record of a call. The **CDRs** entry in the side menu shows the CDRs of the calls entering and leaving the telephony service integrated in Krill, within a date range.

![CDRs list](/img/krill2/pbx/vue3/cdrs.png)

## The calls list

Each row is a call. The columns are:

| Column | What it shows |
| --- | --- |
| **Start Time** | Date and time the call started. |
| **CPE** | The call's CPE. Clicking it opens that CPE in Monitoring. If it is not known, it shows `-`. |
| **Source** | The source number. Clicking it filters the list by that number. |
| **Destination** | The destination number. Clicking it filters the list by that number. |
| **Duration** | For answered calls, the billable time (with a phone icon); for the rest, the call's duration. |
| **Disposition** | How it ended: **Answered**, **No answer**, **Busy** or **Failed**, with its icon and colour. |

Clicking a row expands it and shows all the attributes of the record. The column selector in the corner of the table lets you show or hide columns.

::: tip One screen, all calls
By default the list shows the calls of **all CPEs** (the title reads **CDRS All CPEs**) and of **today**.
:::

## Choosing the period

The date range button in the header opens the **Select Date Range** picker:

![Date range picker](/img/krill2/pbx/vue3/cdrs-tiempo.png)

- **Quick Selection**: **Last hour**, **Last 6 hours**, **Last 12 hours**, **Last 24 hours**, **Last 7 days** and **Last 30 days**.
- **Custom Range**: **Start Date & Time** and **End Date & Time**. The **Selected Range** box shows the result.

Confirm with **Accept**. If the start is after the end, the picker warns that the range is not valid.

## Filtering calls

The **Advanced Filters** button opens a dialog with three filters:

| Filter | What it does |
| --- | --- |
| **Dispositions** | The result of the call: **- All calls -**, **Answered**, **No answered**, **Failed** or **Busy**. |
| **Source** | Source number. |
| **Destination** | Destination number. |

**Accept** applies the filters and goes back to the first page. **Reset filters** removes the filters and sets the period back to today.

In addition, clicking a number in the **Source** or **Destination** columns applies that number as a filter right away. The filters and the period are saved in the page address, so they can be shared.

## Automatic refresh

The **Auto refresh: Every 60s** button in the header means the list reloads itself every 60 seconds. It is on by default; clicking it switches to **Auto refresh: Disabled**. The refresh button in the header reloads the list at any time.

## A CPE's calls

If you reach this screen from a CPE in Monitoring, the list is filtered by it and the title shows the CPE's name. Its menu offers **View Host**, which goes back to the CPE, and **View all CDRs entries**, which removes that filter and shows all the calls.
