---
title: Logger | API Reports
description: Review the requests received by the Krill API.
lang: en-US
prev: /krill2/logger/admin-logs
next: null
tags:
- krill2
- module
- logger
- api
- reports
---
# Logger | API Reports

**API Reports** lists the requests received by the Krill API. It is especially useful when an external CRM or another system is connected: it shows what it sent, what Krill answered and why a request failed.

![API Reports](/img/krill2/logger/vue3/api-request-logs.png)

## The list

Each row is a request. By default the last **24 hours** are shown, newest first.

| Column | Content |
| --- | --- |
| **Requested at** | When it was received. |
| **User** | The user who made it. If there is none, *Local server* is shown. |
| **Remote Addr** | Source IP. Click it to copy it to the clipboard. |
| **Response time** | Seconds Krill took to answer. Useful to spot slow requests. |
| **Status Code** | HTTP result, colour-coded: green for 2xx, amber for 4xx, red for 5xx and grey for the rest (for example redirects). |
| **Method** | `GET`, `POST`, `PUT`, `PATCH` or `DELETE`. |
| **Path** | The API address that was called, for example `/api/v2/isp/cpes/`. |
| **Host** | The server that handled the request. |
| **View** | The Krill function that processed it. |

Some of these columns may be hidden: the column selector in the right corner of the header lets you choose them. Click a header to sort by that column when it is sortable.

### See the detail of a request

The arrow at the left end of each row expands four boxes:

| Box | Content |
| --- | --- |
| **Query Params** | The parameters in the address (`?key=value`). |
| **Data** | The body sent by the caller. |
| **Response** | What Krill answered. |
| **Errors** | The error returned, highlighted in red, if there was one. |

Each box shows its data as a readable list of field and value. **Show raw** displays the exact text and **Show readable** goes back to the list. An empty box says **No data**. Only one row can be expanded at a time.

::: tip Investigating an error
Filter by an error status code, expand the request and look at **Errors** first and then **Data**: most often the external system is sending an incorrect field.
:::

## Choose the period

The period button (**Last 24 hours** by default) opens the **Select Date Range** dialog, with **Quick Selection** (from **Last hour** to **Last 30 days**) or a **Custom Range** with start and end date and time. Click **Accept** to apply it.

![Date range selector](/img/krill2/logger/vue3/api-request-logs-tiempo.png)

## Filter

- **Search box in the top bar.** It accepts `key:value` filters for `data`, `errors`, `host`, `method`, `path`, `user`, `query_params`, `remote_addr`, `response`, `view`, `view_method`, `status_code` and the two date limits. The filters icon next to the search box opens a dialog with one field per filter.

  ![API Reports filters dialog](/img/krill2/logger/vue3/api-request-logs-filtros.png)

- **Advanced Filters** (the sliders icon in the page bar). It opens a dialog with **User**, **Method** (*ALL*, `GET`, `POST`, `PUT`, `PATCH`, `DELETE`), **Path**, the minimum response time and the **Status Code** (*ALL*, *OK* for 2xx responses or *ERROR* for 4xx and above). **Accept** applies the filter and **Reset filters** removes it. The period is kept.

## Export to CSV

**Export this page to CSV** downloads the rows of the current page, with the filters and period applied, as an `APIRequestLogs_<date>.csv` file. To export more rows, increase the rows per page first. The refresh icon reloads the data.
