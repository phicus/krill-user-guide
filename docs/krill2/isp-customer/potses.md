---
title: ISP Customer | POTSes
description: Phone lines list.
lang: en-US
prev: /krill2/isp-customer/cpes
next: /krill2/isp-customer/cpe-profiles
tags:
- krill2
- module
- isp
- potses
- telephony
- realm
---
# ISP Customer | POTs

A **POTS** line (*Plain Old Telephone Service*) is a phone line of a CPE. This list gathers all the lines of the selected realm so you can see them at a glance and reach their editing quickly.

![POTs list](/img/krill2/isp-customer/vue3/pots.png)

## What the list shows

| Column | Content |
| --- | --- |
| **Port #** | The CPE phone port the line corresponds to; the one in use is highlighted. |
| **Customer** and **CPE** | The customer and the CPE the line belongs to. Each is a link to its page. |
| **CLI** | The line's phone number. |
| **Label** | A name or identifier for the line. |
| **SIP Username** and **SIP Password** | Registration credentials. |
| **PBX Ext.** | Whether the line is an extension of the virtual PBX (*Yes* or *No*). |
| **Context** | The call context applied to it. |
| **Language** | Spanish, English, French, German, Italian, Portuguese or Catalan. |
| **DTMF**, **Voicemail**, **Voicemail password** and **Billing profile** | The remaining line settings, available in the column selector. |

The list supports **Export to CSV**, the **Realm** selector and selecting several rows to **Delete selected**.

## Creating or changing a line

Lines are **not added from this list**: they are created and edited in the page of the [CPE](/krill2/isp-customer/cpes.html#the-cpe-s-pots-lines) they belong to. The pencil in the **Actions** column takes you straight there.
