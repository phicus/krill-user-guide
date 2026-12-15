---
title: Logger
description: A record of who did what on the platform, in both the admin and the API.
lang: en-US
prev: null
next: /krill2/logger/admin-logs
tags:
- krill2
- module
- logger
- logs
- admin
- api
---
# Logger

**Logger** records who did what on the platform. Use it to audit the changes made from the admin, to see which requests the API receives and to find the origin of an error when an external CRM or another system is integrated with Krill.

The side menu has three entries:

| Entry | What it shows |
| --- | --- |
| **Logger Dashboard** | A summary of the last 24 hours of activity. This page. |
| [**Admin Logs**](/krill2/logger/admin-logs.html) | The actions made in the admin: additions, changes and deletions. |
| [**API Reports**](/krill2/logger/api-reports.html) | The requests received by the API, with their result and data. |

## The dashboard

![Logger dashboard](/img/krill2/logger/vue3/dashboard.png)

The home screen, **Logger Dashboard**, has two parts:

- **Menu Shortcuts**: a shortcut to **Admin Logs** and another to **API Reports**.
- **Latest API requests**: the latest requests to the API, with method and path, user, source IP address and how long ago they were received. Clicking a row opens that request in **API Reports**. **View all** opens the full list.
