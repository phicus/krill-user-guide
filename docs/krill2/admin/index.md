---
title: Schemas (Admin)
description: Administration forms generated from the API schema.
lang: en-US
prev: null
next: null
tags:
- krill2
- module
- admin
- schemas
- api
---
# Schemas (Admin)

**Schemas** (in Spanish, **Esquemas**; the application opens at `/schemas` and is also known as **Admin**) is Krill's generic administration application. Its screens are not written one by one: they are generated from the API schema. Every administrable backend resource has:

- a **list**,
- a **create** form and
- an **edit** form,

and all three look the same for every resource. What you learn with one applies to all the others.

::: tip Which resources appear
The application only shows the operations the backend tags as `admin` in its OpenAPI schema. That is why the menu content depends on your installation: when the backend adds or removes a resource, it appears or disappears without any change to the interface. Resource and field names (for example NAPs, OLTs, IPv4 leases or logs) are the ones defined by the API.
:::

## Home

![Schemas home](/img/krill2/admin/vue3/home.png)

The **Schemas · Admin** screen summarizes what the API offers and gives direct access to each resource.

- **Counters at the top**: **Resources**, **Admin operations** and **Last updated** (the time the schema was loaded).
- **Shortcuts**: one card per operation, grouped by tag (in the screenshot, *Admin*, *Dcim*, *Gis*, *Iplease*...). Each card carries a badge with the operation type (**GET** for lists, **POST** for create, **DELETE** for delete) and opens its screen when clicked.
- **Refresh schema**: reads the API schema again. Use it if the backend has changed and you do not see a new resource.

If the API has no admin operations, the screen shows **No admin operations available** with a **Refresh schema** button.

::: tip Keyboard
On the home screen you can move through the cards without the mouse: the arrow keys move the selection, **Enter** opens the selected card and **Escape** clears the selection.
:::

### Side menu

The side menu repeats the same operations. It starts with **Home** and continues with the resources, grouped under one header per tag. List entries (for example *List of NAPs*) open the resource list, and create entries (for example *Create a NAP*) open the creation form directly.

## Lists

![IPv4 leases list](/img/krill2/admin/vue3/lista-leases.png)

A list shows a resource's records in a table. Its top bar has the resource title, its description, a **refresh** button and, if the resource allows creating records, a **New** button.

- **Columns.** They are generated from the resource schema, so each list has its own. Dates are shown as `YYYY-MM-DD HH:MM:SS`. The column selector in the corner of the table lets you show or hide columns, and the choice is remembered separately for each resource.
- **Sorting and paging.** Sorting and paging are done by the server. At the bottom you choose the number of rows per page (**Items per page**, 25 by default) and move between pages; the counter shows the range and the total, for example *1-25 of 20000*.
- **Search.** The **Search** field in the application's top bar filters the list you have open. **It only works in lists**: on the home screen and in forms it does nothing.
- **Filters in the URL.** The search, page, rows per page and sort order are stored in the page address. Copying it shares the same result with a colleague, and going back from a record returns you to the list as you left it.
- **Opening a record.** Clicking a row opens its detail page (see [Edit a record](#edit-a-record)).
- **Actions.** The **Actions** column has a three-dot menu with what can be done on that record (see [Record actions](#record-actions)). If the record offers none, the button appears disabled.

![Logs list](/img/krill2/admin/vue3/lista-logs.png)

Other states a list can show:

| Situation | What you see |
| --- | --- |
| The resource has no records | **No items yet**, with a **Create the first one** button if the resource allows creating. |
| Loading the data fails | **Error loading items** and a **Retry** button. |

::: tip Read-only lists
Some resources, such as logs or leases, are for consulting only: their list has no **New** button and the records cannot be modified.
:::

## Create a record

![OLT create form](/img/krill2/admin/vue3/crear-olt.png)

1. Click **New** in the resource list, or open the create entry from the side menu or the home screen.
2. Fill in the form. Its fields come from the API schema: each resource has its own, and required fields are marked in red with the text *required information* until they are filled in. Fields with a default value appear already filled in (in the screenshot, **Snmp Community** with `public`).
3. Click **Create**. The button stays disabled while a required value is missing or a value is invalid.

When it finishes, a message confirms **The object has been created correctly** and you return to the screen you opened the form from (or, if you opened it directly, to the resource list). If the server rejects the data, **An error occurred while creating the object** is shown and the form is kept so you can fix it.

The other two buttons:

- **Reset** returns the form to its initial state.
- **Cancel** discards what you typed and leaves without asking.

::: warning Unsaved changes
If you leave the form some other way (side menu, browser Back button) with data typed in, the application asks **You have unsaved changes. Discard them?**
:::

### Location fields

Resources with coordinates (for example a NAP or a location) show a **Location** picker with the **Address**, **Latitude** and **Longitude** fields. You can search for an address and choose it from the results, type the coordinates by hand (latitude must be between -90 and 90, longitude between -180 and 180) or click **Use my location** so the browser detects yours.

## Edit a record

1. In the list, click the record's row.
2. The detail page shows the resource name, the record identifier (for example `#42`) and the same form as the create one, filled in with the current data.
3. Change what you need. While there are changes, the **Unsaved changes** tag is shown.
4. Click **Save**. It is only enabled when there are changes and all values are valid.

When you save, the message **The object has been updated correctly** confirms the change and you return to the list you came from, with its page and filters. The **Discard changes** (restores the original values) and **Cancel** (leaves without asking) buttons work as in the create form. If the server rejects the change, **An error occurred while updating the object** appears.

If the record cannot be found, the screen shows **The requested item could not be found**.

::: tip Resources that cannot be edited
If the resource has no update operation, the detail page is read-only: it shows all the record's fields in cards, with no save buttons. The actions the record allows (for example, deleting it) are in the menu in the page header.
:::

## Record actions

The three-dot menu in the **Actions** column (and the one in the header of a read-only detail page) offers the operations the API declares for that particular record, so they vary by resource and record. They behave in three ways:

- **Delete.** It asks for confirmation (**Are you sure you want to delete this object?**) and cannot be undone.
- **Actions with data.** They open a dialog with a small form; fill it in and click **Send**. Actions that only return information show it in the dialog in read-only mode.
- **Links.** They open another screen or an external address.

When an action succeeds, **Action performed successfully** is shown and the list refreshes; if it fails, **Action failed**.
