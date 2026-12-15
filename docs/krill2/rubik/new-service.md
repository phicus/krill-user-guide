---
title: Rubik | New service
description: Three-step wizard to create wholesale services, with the three coverage search methods.
lang: en-US
prev: /krill2/rubik/services
next: /krill2/rubik/trouble-tickets
tags:
- krill2
- module
- rubik
- mutualization
- mutualized
- bitstream
- services
- coverage
- creation
---
# Rubik | New service

**Services > New service** opens a three-step wizard to create a wholesale service. The **New service** button on the dashboard, the services list and the kanban opens the same wizard.

| Step | What you do |
| --- | --- |
| 1. **Coverage** | You search the address and check that the owner can provide service there. |
| 2. **Customer data** | You fill in the customer and service data. |
| 3. **Summary** | You review everything and create the service. |

The buttons at the bottom are **Back**, **Cancel**, **Next** and, in the last step, **Create service**. You cannot move forward until the current step is complete, and the step 2 and 3 tabs stay disabled until then.

::: tip Cancel
**Cancel** goes back to the screen from which the wizard was opened. If a coverage has already been chosen or data has been entered, the application asks for confirmation before discarding them.
:::

## Step 1: Coverage

Coverage can be searched in three ways, chosen with the **Map**, **Address** and **Code** tabs. The application remembers the method used last time and also stores it in the URL (`?mode=map`, `?mode=address` or `?mode=code`).

In the three methods the path is the same: you locate the address, choose the specific unit (the building, staircase, level or product) and check coverage. When the owner confirms there is coverage, the **Coverage confirmed with** label appears followed by the owner name and **Next** is enabled. If there is none, a notice says **This address has no coverage with** that owner and you cannot continue.

::: warning Changing method
Switching tab discards the coverage chosen so far. The same happens when you modify any search field.
:::

### By map

![Coverage search by map](/img/krill2/rubik/vue3/crear-mapa.png)

The **Map** tab shows the search box on the left and the map on the right, with the **Latitude** and **Longitude** of the chosen point. When opened, if the browser allows it, the map centers on your location; if there is no permission, or the connection is not secure, it centers on the company headquarters.

1. Locate the address in one of these ways:
    - Type in **Search an address** (results are proposed from three characters) and choose one.
    - Click on the map to choose a point: the application proposes the matching address.
2. The **Address details** block appears with the proposed data. Review and correct it if needed before searching:

    | Field | Notes |
    | --- | --- |
    | **Postal code** | Required and numeric. |
    | **Street number** | Required and numeric. |
    | **Street name** | Required. |
    | **Street type**, **Locality**, **City**, **State / Province** and **Country** | Optional. |

    The **Clear** button empties the form.
3. Click **Search coverage here**. The addresses found are listed under the **Addresses** title and marked on the map with the color of their owner. If there are none, **No matches found** appears.
4. Click an address (in the list or on the map). The list of **Sub-addresses** opens, with one card for each building, staircase, level or door available. The cross takes you back to the address list; long lists are paginated.
5. On the sub-address card, click **Verify coverage**. If the owner works with products, the button is **Get products** and unfolds the list of available products: choosing one verifies coverage for it. If the address has no sub-addresses, the application says **No sub-addresses were found for this address**.

### By address

![Coverage search by address](/img/krill2/rubik/vue3/crear-direccion.png)

The **Address** tab searches the owners' address database by filling in the postal data. The form is on the left and the results table on the right.

1. Fill in at least the **Postal code** or the **Street name**. The form also accepts **Locality**, **City**, **State / Province**, **Street type** and **Street number**.
2. Click **Search**. The button is only active if there is a postal code or a street name.
3. The table shows, for each address, **Postal code**, **Locality**, **City**, **State / Province**, **Street type**, **Street name**, **Street number** and **Source** (the owner that provides it; hover to see the **Address ID**). Click a row to choose the address.
4. The **Sub-addresses** list appears, with one card for each building, staircase, level or door and the owner label. Each card has a button with the owner's product; clicking it verifies coverage. If the owner works with products, the button is **Get products** and unfolds the list to choose one. The list supports **Sub-addresses per page** (12, 24, 48 or all) and pagination.

::: tip Help while filling in
The **Locality**, **City**, **State / Province**, **Street name** and **Street type** dropdowns propose the values that exist and fill themselves in when there is only one option. When you type a full postal code (five characters or more), the table already shows its addresses without clicking **Search**. The trash icon empties the form and the results.
:::

::: warning Street number
The chosen address must have a numeric street number. If it does not, the application warns **The street number must be numeric** and does not load the sub-addresses.
:::

### By IUA or GESCAL code

![Coverage search by code](/img/krill2/rubik/vue3/crear-codigo.png)

The **Code** tab is for when you already know the identifier of the address at the owner.

1. Type the code in **IUA / GESCAL code**.
2. Click **Search** or press **Enter**.
3. A card appears for each owner and product that recognises the code, with the owner label and the code. Click the button with the product name to verify coverage.

If the code returns nothing, the application says **No matches found**. The cross in the field clears the code and the results.

## Step 2: Customer data

With coverage confirmed, **Next** opens the service form. The fields are defined by each owner, so they may vary. The usual ones are:

| Field | Notes |
| --- | --- |
| **Owner**, **Product** and **Address UID** | They come from the coverage and cannot be edited. |
| **Service profile** | Chosen among the profiles the owner offers for that address. |
| **PPAI** | Interconnection point. If the coverage offers only one, it is filled in automatically and cannot be changed; if it offers several, you must choose. |
| Customer data | Customer name, **External ID**, **Phone**, comments and other data the owner asks for. |
| **Remote ID** | Remote identifier of the service, according to the owner's specifications. |

Above the form, the coverage **UIDs** appear as labels. **Next** is enabled when the form is valid.

::: tip Going back
If from step 2 you go back to step 1 and choose another coverage, the customer data already typed is kept, except what depends on the coverage. If the new owner has a different form, the data for which it has no field is discarded.
:::

## Step 3: Summary

The summary lists all the data that will be sent. Review it and click **Create service**; while it is sent, the button shows **Creating...**. If all goes well, **Service created successfully** appears and the page of the new service opens, which from then on goes through the states of the owner's procedure. If it fails, **An error occurred while creating the service** is shown with the detail, and the data is kept so you can correct it.

## Create a ticket if something fails

If any owner supports trouble tickets, the wizard bar shows the **Create trouble ticket** button. It opens the [ticket form](/krill2/rubik/trouble-tickets.html#create-a-ticket) with the owner already chosen (if the coverage belongs to an owner that supports tickets) and, with the **Append info to comments** buttons, lets you paste into the comment the **Address**, the **Sub address**, the **UIDs codes** and the **Last error message** from the wizard.
