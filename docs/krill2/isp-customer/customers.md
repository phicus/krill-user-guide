---
title: ISP Customer | Customers
description: Customers' list, creation and editing.
lang: en-US
prev: /krill2/isp-customer/
next: /krill2/isp-customer/cpes
tags:
- krill2
- module
- isp
- customers
- realm
---
# ISP Customer | Customers

The main Customers view shows the list of customers grouped by Realm (there can be one or more Realms), and in it you can make bulk changes by selecting several at once.

A **customer** is the person or entity CPEs hang from. To create a CPE, the customer it belongs to must exist first.

## The customers list

![Customers list](/img/krill2/isp-customer/vue3/customers.png)

Each row is a customer. The default columns are actions, ID, realm, name, external ID, address, locality and comment. The column selector adds surname, city, number of CPEs and the creation and update dates.

Clicking the name opens the customer's page.

The list header offers:

- **Add new**: opens the creation form.
- **Export to CSV**: downloads the list's result.
- **Delete selected**: appears when one or more rows are ticked.

Search is free text.

::: danger Deleting a customer
Deleting a customer also deletes **all of their CPEs and POTS lines**. The confirmation reminds you of it and the action cannot be undone.
:::

## Creating a customer

1. Click **Add new** in the list header.
2. Choose the **Realm** the customer belongs to. It is required.
3. Fill in the **Name**, also required, and any other data you have.
4. Click **Create new**.

![Create a customer](/img/krill2/isp-customer/vue3/customer-nuevo.png)

| Field | What to enter |
| --- | --- |
| **Name** and **Surname** | The customer's name. Only the name is required. |
| **External ID** | The customer's identifier in another system, such as the national ID or the CRM/ERP ID. |
| **Country**, **City**, **Locality** and **Postal Code** | The customer's location. City and locality are picked from the ones defined. |
| **Address** | The customer's address, not the address of their CPEs. |
| **Latitude** and **Longitude** | The customer's coordinates. They are filled in automatically when you choose a proposed address. |
| **Comment** | Anything useful to contact the customer, such as a phone number. |

While you type the address, the **Customer Address** section looks for matches and shows a map with a list of proposed **Addresses**:

- If the customer has no coordinates yet, the first proposal is chosen automatically.
- Clicking another proposal, or clicking directly on the map, moves the position and fills in **Latitude** and **Longitude**.
- If nothing matches, the panel shows "No match found for the address entered".

::: tip
If you leave the page with unsaved changes, the application warns you first.
:::

## The customer page

![Customer page](/img/krill2/isp-customer/vue3/customer-detalle.png)

The page has two tabs:

- **Personal Data**: the creation fields, the map and the proposed addresses. **Update** saves the changes.
- **CPEs**: the customer's devices. From here you can **delete selected** or **set lat/long selected** on several CPEs at once. Clicking a CPE opens its page.

The three-dot menu in the page header lets you delete the customer.
