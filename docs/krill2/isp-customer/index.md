---
title: ISP Customer
description: Management of customers, CPEs, phone lines and profiles.
lang: en-US
prev: null
next: /krill2/isp-customer/customers
tags:
- krill2
- module
- isp
- customers
- cpes
- realm
---
# ISP Customer

**ISP** (shown as **Clientes** in the Spanish interface) is the application where the operator's customers and the equipment they have at home are created, modified and removed.

![ISP overview](/img/krill2/isp-customer/vue3/dashboard.png)

Its menu contains the following elements:

- [Customers](/krill2/isp-customer/customers.html): It is used for the customers' administrative information.
- [CPEs](/krill2/isp-customer/cpes.html): It is used for the information of the devices that are going to be connected in the final facilities.
- [POTs](/krill2/isp-customer/potses.html): It is used for the information of the telephones that are associated to the CPEs.
- [CPE Profiles](/krill2/isp-customer/cpe-profiles.html): It is used for the different fares that can be applied to the CPEs depending on the technology; the same bap is used for GPON, WiMAX, Docsis y G.HN speeds.
- [Contexts](/krill2/isp-customer/contexts.html): It is used for the call context the PBX is going to use to decide whether to enable the call to a particular number or not.

::: tip CUSTOMERS - CPEs relationship
Customer is what we call a customer. CPE is what we call the subscriber's terminal that allows the final connection at the customer's home (it can be the antennas in WiMAX, the ONTs in Fiber and the CMs in DOCSIS).
A customer can have several CPEs. A CPE cannot belong to several customers at once.
:::

## Basic concepts

| Concept | What it is |
| --- | --- |
| **Customer** | The person or entity receiving the service. A customer can have several CPEs. |
| **CPE** | The device installed at the customer's home: an ONT on GPON, an antenna or router on WiMAX, a cable modem on DOCSIS or a router on G.HN. A CPE belongs to a single customer. |
| **POTS** | A phone line of a CPE. It is configured inside the CPE's page. |
| **CPE profile** | An access plan: the download and upload speed of a technology. |
| **Context** | A set of call rules that decides which destinations a POTS line can call. |
| **Realm** | The domain each customer belongs to. Almost every screen works on a realm. |

::: tip Realms
Every list header has a **Realm** selector. **All Realms** shows all the data; choosing one limits the list to that realm. When creating a customer you must say which realm it belongs to.
:::

The home screen (**Home**) shows a shortcut to each of these sections (**Menu Shortcuts**).

## How lists work

All ISP lists behave the same way:

- **Search.** The top bar filters the list. In Customers it is free text; in CPEs it accepts `key:value` filters (see [CPEs](/krill2/isp-customer/cpes.html#searching-cpes)).
- **Filters in the URL.** Search, page, page size and sort order are kept in the page address. Copying it shares the same result with a colleague.
- **Columns.** The column selector (the columns icon at the corner of the table) shows or hides columns. The choice is remembered for each user.
- **Multiple selection.** The checkboxes in the first column select rows so you can apply actions in bulk.
- **Export to CSV.** **Export to CSV** downloads what the list shows. Stay on the page while the export runs.
- **Deletions.** They always ask for confirmation, warn about what will be deleted with them and cannot be undone.
