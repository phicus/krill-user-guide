---
title: PBX | PBXs
description: List, creation, editing, items and diagram of customers' PBXs.
lang: en-US
prev: /krill2/pbx/
next: /krill2/pbx/cdrs
tags:
- krill2
- module
- pbx
- ddis
- groups
- queues
- receptionists
- schedules
- realm
---
# PBX | PBXs

A **PBX** is a customer's virtual PBX. This screen lists the PBXs, lets you create a new one for a customer and opens its edit page and its diagram.

## The PBXs list

![PBXs list](/img/krill2/pbx/vue3/pbxs.png)

Each row is a PBX. The columns are:

| Column | What it shows |
| --- | --- |
| **Actions** | The pencil opens the edit page, the diagram icon opens the [PBX diagram](#pbx-diagram) and the trash can deletes it. |
| **ID** | PBX identifier. |
| **Realm** | The customer's realm. Clicking it filters the list by that realm. |
| **Customer** | The customer the PBX belongs to. Clicking the name opens the edit page. |
| **DDIs** | How many DDIs it has. Clicking it opens the page on the **DDIs** tab. |
| **Items** | One counter per kind of item: POTS lines used as extensions, those same lines with voicemail, **Groups**, **Queues** and **Receptionists**. Clicking one opens the page on its tab. Kinds with no items are not shown. |
| **Default Context** | The PBX's call context. |
| **Language for voice-overs** | The language of the voice-overs, with its code, for example *Spanish (es)*. |
| **Out DDI** | The DDI used for outgoing calls. |
| **Ring time** | The seconds each extension rings. |

The **Realm** selector in the header filters the list by realm, and the refresh button in the header reloads the data. The rest of the list behaviour (columns, order, filters in the URL) is described in the [module introduction](/krill2/pbx/index.html#how-lists-work).

## Creating a PBX

Each customer has their own PBX. Creation always starts from a customer:

1. Click **Add new PBX…** in the header.
2. Choose the **Realm** and search for the **Customer** in the dropdown (the search runs when you type 3 or more characters).
3. Depending on the customer, the dialog offers one of these options:
    - If they **have no PBX**, the **Add new PBX** button appears. Clicking it creates the PBX and opens its edit page.
    - If they **already have a PBX**, a **PBX** selector appears with the customer's PBXs and the **Edit PBX** button, which opens the page of the selected one.

The new PBX is created with initial values: the language *Spanish (es)*, the first available context, all the holidays defined in [Holidays](/krill2/pbx/holidays.html) and a comment `PBX of <customer>`. All of it can be changed afterwards on the PBX page.

::: tip Extensions
A PBX's extensions are the customer's POTS lines marked as **PBX Ext** in their CPE. If the dropdown is empty when choosing extensions for a DDI, group or queue, the message tells you to mark the customer's POTS lines as PBX Ext (with a CLI of up to 8 digits) in their [CPE](/krill2/isp-customer/cpes.html#the-cpe-s-pots-lines).
:::

## Deleting PBXs

- The trash can in a row deletes that PBX, after asking for confirmation (*Delete the PBX of …?*).
- To delete several, tick the checkboxes and click **Delete selected…**.

::: danger
Deleting a PBX cannot be undone.
:::

When done, a notice says how many PBXs were deleted and, if any failed, how many and why.

## The PBX page

![PBX page](/img/krill2/pbx/vue3/pbx-detalle.png)

The header shows **PBX edition: #n** and the customer's name. Its buttons are:

- The refresh button, which reloads the PBX from the server.
- The button with the customer's name, which opens their page in ISP.
- **PBX Scheme #n**, which opens the [diagram](#pbx-diagram).
- **Update PBX**, which saves the changes to the general configuration and returns to the screen the page was opened from.
- **Delete PBX**, which deletes the PBX after asking for confirmation.

The page has two tabs: **Basic Data** and **History**. If there are unsaved changes, the application asks before leaving the page.

::: warning Two ways of saving
The fields in the **Main configuration**, **Incoming** and **Outgoing** sections are saved with **Update PBX**. The **Items** (DDIs, groups, queues, receptionists and schedules) are saved separately: each one with the button of its own dialog, and they apply immediately, without waiting for **Update PBX**.
:::

### Main configuration

| Field | What it is for |
| --- | --- |
| **Ring Time** | Seconds each extension rings, from 1 to 90. |
| **Schedule** | The schedule the PBX follows, chosen among the schedules defined in the **Schedules** tab. The `----` option leaves the PBX without a schedule. |
| **Language** | Language of the PBX's voice-overs. You can choose Spanish, English, French, Catalan, German, Italian and Portuguese. |
| **Contexts** | The PBX's call context, from the [contexts](/krill2/pbx/contexts.html) list. |
| **Comment** | Free text. |
| **Holidays** | The holidays that apply to this PBX, as tags. You can pick them from the [Holidays](/krill2/pbx/holidays.html) list, remove them with the cross on each tag or add them with the two calendar buttons: one for a **day** and one for a **date range**. |

Holidays are stored as `day/month` (for example `25/12`), as a range (`1/8-15/8`) or as `$easter$` for the movable Easter holiday. If a day added by hand is not valid, the form warns with *Invalid date. Format: DD/MM*.

### Incoming

Defines where a call entering the PBX goes depending on when it arrives:

| Field | When it applies |
| --- | --- |
| **Fix** | Fixed destination. |
| **Within the schedule** | Calls arriving within the PBX's schedule. |
| **Outside the schedule** | Calls arriving outside the schedule. |
| **Holidays** | Calls arriving on one of the PBX's holidays. |

The four fields are **destination** selectors. A destination can be **None** (no destination: the call is hung up) or an element of the PBX, shown with its icon, its colour and a `type:description` label: `pots` for an extension, `vm` for a voicemail, `grp` for a group, `que` for a queue and `rec` for a receptionist (for example `rec:Menu principal`). The same destination selectors appear in DDIs, groups, queues and receptionists.

### Outgoing

- **Outbound DDI**: the PBX DDI used for outgoing calls. You can only choose DDIs that already exist in the **DDIs** tab.

### Items

Items are organised in five tabs. They all work the same way:

- The **Add new …** button in the top right corner (or the big button, if the tab is empty) opens the creation dialog.
- Each item is a card. Clicking the card or its pencil opens the edit dialog, and its trash can deletes it.

::: warning Immediate deletion
The trash can on item cards deletes the item right away, without asking for confirmation.
:::

#### DDIs

A DDI is an incoming number of the PBX. The card shows the number, its **Extensions** and the destination of **Incoming** calls.

| Field | What it is for |
| --- | --- |
| **DDI** | The number. It is mandatory: nine digits starting with 6, 7, 8 or 9, with an optional two-digit international prefix (for example `+34` or `0034`). |
| **Extensions** | The extensions that ring when this DDI is called. |
| **Incoming** | The destination of the call. |

To create one, click **Add new DDI**, fill in the fields and confirm with the same button. To modify it, use **Update DDI**.

#### Groups

A group gathers extensions that ring at the same time.

| Field | What it is for |
| --- | --- |
| **Name** | Mandatory, at least 3 characters. |
| **CLI** | The group's internal number: 1 to 6 digits, not starting with 0. It cannot be the same as another group's or queue's in the PBX. |
| **Extensions** | The extensions that make up the group. |
| **Fail** | Destination for the failure case (shown as **Error** in the diagram). |
| **Out of Schedule** | Destination for calls outside the schedule. |
| **Schedule** | The group's schedule, from the PBX's list of schedules. |
| **Holidays** | Group switch. |
| **Playback monitor** | Group switch. |

The dialog buttons are **Add new Group** and **Update Group**.

#### Queues

A queue answers calls with several extensions and keeps the caller waiting. It shares with groups the fields **Name**, **CLI**, **Extensions**, **Fail**, **Out of Schedule**, **Schedule**, **Holidays** and **Playback monitor**, with the same rules. The dialog is split into two collapsible panels:

- **General**: the fields above.
- **Options**: **Wrap uptime** (0 to 60 s), **Max users** (1 to 50), **User timeout** (from 10 s to 20 min), **Agent timeout** (1 to 60), **Record**, **Announce**, **Announce frequency** and **Periodic announce frequency** (0 to 60 s). **Announce** is chosen from a list of departments, such as *Billing*, *Customer service*, *Finance* or *Human resources*.

The buttons are **Add new Queue** and **Update Queue**.

#### Receptionists

A receptionist is a voice menu. The card shows its **Definition**: the numbered list of options and the destination of each one.

| Field | What it is for |
| --- | --- |
| **Name** | Mandatory, at least 3 characters. |
| **Record** | Mandatory. A number from 0 to 99 is chosen. |
| **Schedule** | The receptionist's schedule. |
| **Fail** and **Out of Schedule** | Destinations for those cases. |
| **Skip repeat record** | Receptionist switch. |

The menu's **Options** can only be added once the receptionist exists:

1. Create the receptionist with **Add new Receptionist**. After saving, reopen it with the pencil.
2. In the **Options** section, fill in the **Name**, the key (**Dial**, from 0 to 19) and the destination (**Jump**) of the new option and click **Add additional option**.
3. Existing options are modified in their row and saved with the check mark; the trash can in the row deletes them.
4. Changes to the general fields are saved with **Update Receptionist**.

#### Schedules

A schedule defines when the PBX is considered to be within the schedule. Each schedule has a name and one or more slots.

1. Click **Add new Schedule**, type the **Name** (at least 3 characters) and confirm with **Add new Schedule**. The dialog stays open on the newly created schedule.
2. Under **Schedule definition**, click **Add additional option** to add a slot.
3. For each slot, set:
    - the **active** checkbox in the first column;
    - **Week day from** and **Week day to**, from Monday to Sunday;
    - the morning range (**Morn. from** and **Morn. to**), mandatory;
    - the evening range (**Ev. from** and **Ev. to**), optional. The "to" fields are enabled once the matching "from" field is set.
4. The trash can on the slot removes it. Save with **Update Schedule**.

The schedule card summarises the active slots, for example `mon-fri: 09:00-14:00 / 16:00-19:00`. To save, an existing schedule needs at least one slot and every slot must have its days and morning range complete.

### History

The **History** tab lists the API requests made on this PBX: date, user, address, host, method, path, view, status code and response time. Expanding a row shows the query parameters, the data sent, the response and the errors. The date selector in the header narrows the period.

## PBX diagram

![PBX diagram](/img/krill2/pbx/vue3/pbx-grafo.png)

The **diagram** is a drawing of the PBX with its DDIs, receptionists, groups, queues, voicemails and extensions, and the links between them: from each DDI to its destination, and from each element to its **Error** and **Out of Schedule** destinations. It opens from the diagram icon in the list or with the **PBX Scheme** button on the PBX page.

- The six buttons on the right of the header show or hide each kind of node: **DDIs**, **Receptionists**, **Groups**, **Queues**, **Voicemails** and **Extensions**.
- The header shows the **Customer** and the **Edit PBX** button goes back to the PBX page.
- The refresh button reloads the diagram.
