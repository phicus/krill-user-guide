---
title: ISP Customer | Contexts
description: Telephony contexts' list and management.
lang: en-US
prev: /krill2/isp-customer/cpe-profiles
next: null
tags:
- krill2
- module
- isp
- contexts
- phone
- pbx
- realm
---
# ISP Customer | Contexts

A **context** groups phone lines and sets which numbers they can call. Every POTS line of a CPE has a context.

![Contexts list](/img/krill2/isp-customer/vue3/contexts.png)

## What the list shows

Each row is a context, with its **ID**, **Realm**, **Name** and **Potses count**, the number of POTS lines using it. The list can be sorted by name.

## Managing contexts

- **Create**: click **Add new Context**, type the name and confirm with **Add Context**.
- **Rename**: the pencil in the **Actions** column opens the name for editing; save it with **Update**.
- **Delete**: the bin deletes the context after asking for confirmation, or **Delete selected** if several are ticked. The action cannot be undone.

A line's context is chosen in the page of its [CPE](/krill2/isp-customer/cpes.html#the-cpe-s-pots-lines). The PBX application also has a **Contexts** entry that opens this same list.

::: warning
The contexts should match the ones defined in Krill through the file.
:::
