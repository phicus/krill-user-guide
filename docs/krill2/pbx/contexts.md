---
title: PBX | Contexts
description: The call contexts used by PBXs and POTS lines, managed from ISP.
lang: en-US
prev: /krill2/pbx/holidays
next: null
tags:
- krill2
- module
- pbx
- contexts
- isp
---
# PBX | Contexts

A **context** is a set of call rules that limits which numbers can be called. It is assigned to the POTS lines of CPEs and also to each PBX, in its **Contexts** field (see [the PBX page](/krill2/pbx/pbxs.html#main-configuration)).

Contexts are not managed inside the PBX application. Its **Contexts** entry in the side menu opens the same list as the **ISP** application, where they are created, renamed and deleted:

![Contexts list](/img/krill2/pbx/vue3/contexts.png)

For each context the screen shows its **ID**, **Realm**, **Name** and **Potses count**. To create, rename or delete contexts, see [ISP Customer | Contexts](/krill2/isp-customer/contexts.html).

::: warning
Contexts must be coordinated with those defined in Krill through a file.
:::
