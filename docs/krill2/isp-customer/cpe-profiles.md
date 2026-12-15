---
title: ISP Customer | CPE Profiles
description: CPE profiles' list and management.
lang: en-US
prev: /krill2/isp-customer/potses
next: /krill2/isp-customer/contexts
tags:
- krill2
- module
- isp
- profiles
- cpe-profiles
- realm
---
# ISP Customer | CPE Profiles

A **CPE profile** is an access plan: it defines the download and upload speed a CPE gets and, depending on the technology, other access parameters. Profiles are separated by technology (GPON, WiMAX, DOCSIS, G.HN) and are assigned to CPEs in their **Speed profile** field.

![CPE profiles list](/img/krill2/isp-customer/vue3/cpe-profiles.png)

## What the list shows

**ID**, **Realm**, **Tech**, **Name**, **Label**, **Internet Access**, **Downstream Profile**, **Upstream Profile** and **CPEs Count**, the number of CPEs using that profile. Check it before deleting or changing a profile.

The list can be sorted and exported to CSV. The **Realm** selector shows the profiles of one realm or all of them.

## Creating a profile

1. Click **Add CPE Profile** in the header.
2. Fill in the form:

| Field | What to enter |
| --- | --- |
| **Name** | A descriptive name for the profile. Required. |
| **Label** | Configuration label for certain technologies. Required. |
| **Technology** | The technology it applies to. |
| **Downstream profile** | Download speed. Required. |
| **Upstream profile** | Upload speed. Required. |
| **Internet Access** | Whether the profile gives Internet access. |

3. Click **Add CPE Profile**.

## Editing and deleting

- The pencil in the **Actions** column opens the same form with the profile's data. Changes are saved with **Update CPE Profile**.
- The bin deletes the profile after asking for confirmation. You can also tick several and use Delete selected. The action cannot be undone.

::: warning
The plan assigned to a CPE must also be defined on the network equipment that applies it, such as the OLT on GPON.
:::
