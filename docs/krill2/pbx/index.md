---
title: PBX
description: Management of customers' virtual PBXs, their calls and their holidays.
lang: en-US
prev: null
next: /krill2/pbx/pbxs
tags:
- krill2
- module
- pbx
- cdrs
- holidays
---
# PBX

**PBX** is the application where customers' virtual PBXs are managed: their incoming numbers (DDIs), how calls are answered, schedules, holidays and the call log.

![PBX overview](/img/krill2/pbx/vue3/dashboard.png)

## Basic concepts

- **PBX**: A customer's virtual PBX. Each PBX belongs to a customer and has no name of its own: it is identified by its customer and its number.
- **DDI**: An incoming number of the PBX. Each DDI decides where the call it receives goes.
- **Extension**: A POTS line of the customer marked as **PBX Ext** in its CPE. It is what rings when a call reaches a DDI, a group or a queue.
- **Group**: A set of extensions that ring at the same time.
- **Queue**: A call waiting queue served by several extensions.
- **Receptionist**: A voice menu that answers the call and sends the caller to a destination depending on the key pressed.
- **Schedule**: Time slots by day of the week that separate calls "within the schedule" from calls "outside the schedule".
- **Holiday**: A day (or a date range) on which PBXs apply the holidays destination.
- **CDR**: The record of a call.

::: tip Before creating a PBX
Extensions come from the customer's POTS lines. If the customer does not have lines marked as **PBX Ext** yet, create them first in the [CPE](/krill2/isp-customer/cpes.html#the-cpe-s-pots-lines) page.
:::

## Side menu

The menu offers, in this order:

1. **PBX home**: summary of the day.
2. [**PBXs**](/krill2/pbx/pbxs.html): customers' PBXs, their editing and their diagram.
3. [**CDRs**](/krill2/pbx/cdrs.html): the call log.
4. [**Holidays**](/krill2/pbx/holidays.html): the holiday calendar that PBXs apply.
5. [**Contexts**](/krill2/pbx/contexts.html): opens the ISP contexts list.

## Home

The PBX home screen shows a shortcut to each section of the menu (**Menu Shortcuts**): PBXs, CDRs, Holidays and Contexts.

## How lists work

The PBX lists (PBXs, CDRs and Holidays) work like those of the other modules:

- **Filters in the URL.** The page, the number of rows, the order and the filters are saved in the page address. Copying it shares the same result with a colleague.
- **Columns.** The column selector, in the corner of the table header, lets you show or hide columns.
- **Multiple selection.** In PBXs and Holidays, the checkboxes in the first column let you delete several rows at once with **Delete selected**.
- **Deletions.** Deletions from the lists ask for confirmation and cannot be undone.
