---
title: Logger | Admin Logs
description: Review the actions made in the Krill admin.
lang: en-US
prev: /krill2/logger/
next: /krill2/logger/api-reports
tags:
- krill2
- module
- logger
- admin
- audit
---
# Logger | Admin Logs

**Admin Logs** records the actions made from the Krill admin: which user added, changed or deleted which object, and when. Use it to answer questions such as "who deleted this CPE?" or "when was this customer changed?".

![Admin Logs](/img/krill2/logger/vue3/admin-logs.png)

## The list

Each row is an action. By default the last **24 hours** are shown, newest first.

| Column | Content |
| --- | --- |
| **Datetime** | The exact moment of the action. Click the header to change the order. |
| **User** | Who did it. If there is no user, *Local server* is shown. |
| **Action** | *Addition* (green), *Change* (amber) or *Deletion* (red). |
| **Content Type** | The kind of data affected, for example `Isp \| cpe` or `Authentication and Authorization \| user`. |
| **Object** | The name of the affected object, for example a CPE name. |

The column selector, in the right corner of the header, lets you hide or show columns. At the bottom of the table you choose how many rows to see per page and move between pages.

### See the detail of an action

The arrow at the left end of each row expands it and shows the **Change message**: which fields were modified. By default it is a readable list of field and value. **Show raw** shows the text exactly as the system stored it, and **Show readable** goes back to the list. If the action stored no detail, **No data** is shown.

## Choose the period

The button with the active period (**Last 24 hours** by default) opens the **Select Date Range** dialog:

![Date range selector](/img/krill2/logger/vue3/admin-logs-tiempo.png)

- Under **Quick Selection** pick **Last hour**, **Last 6 hours**, **Last 12 hours**, **Last 24 hours**, **Last 7 days** or **Last 30 days**.
- Under **Custom Range** enter the **Start Date & Time** and the **End Date & Time**. The dialog shows the **Selected Range** and warns if the start is not before the end.
- Click **Accept** to apply the period.

## Filter

There are two ways to filter, and you can combine them:

- **Search box in the top bar.** It accepts `key:value` filters. The available keys are `user`, `change_message`, `content_type`, `object_repr`, `action_flag` and the two date limits. The filters icon next to the search box opens a dialog with one field per filter and buttons to clear and search; a badge shows how many filters are active (the period counts as two).

  ![Admin Logs filters dialog](/img/krill2/logger/vue3/admin-logs-filtros.png)

- **Advanced Filters** (the sliders icon in the page bar). It opens a shorter dialog with **User**, **Content Type**, **Object** and **Action** (*All*, *Addition*, *Change* or *Deletion*). **Accept** applies the filter and **Reset filters** removes it. The chosen period is kept.

::: tip Example
To find out who deleted a CPE: filter **Action** by *Deletion* and **Content Type** by `cpe`, and widen the period to **Last 7 days** or **Last 30 days**.
:::

## Export to CSV

**Export this page to CSV** downloads the rows currently on screen (the current page, with the filters and period applied) as an `AdminLogs_<date>.csv` file. If you need more rows, increase the rows per page first. The button is disabled when the list is empty.

The refresh icon in the bar reloads the data.
