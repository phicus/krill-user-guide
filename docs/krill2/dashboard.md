---
title: Dashboard
description: Krill's main view.
lang: en-US

prev: users
next: null
tags:
- krill2
- dashboard
- meta-buscador
- widgets
- menú de usuario
- usuario
- logout
---
# Dashboard

When the user logs in to the web interface, the dashboard of the active module (by default **Monitoring**) is shown:

![Dashboard](/img/krill2/main/vue3/dashboard.png)

Here we also find the elements that will accompany us in the rest of Krill2's pages:

- [Toolbar and local search](#toolbar-and-local-search)
- [User menu](#user-menu)
- [Side menu and meta search](#side-menu-and-meta-search)

KrillUI's home page can be customized with several widgets, which let you see the general state of the network, the most critical host and service incidents, the health of the monitoring system, etc.

The dashboard header shows the monitoring version status, when the data was last updated, the **minimum business impact** selector (it filters problems by their impact) and the **Refresh** button to reload the data.

## Customizing the dashboard

Click the 3-dot icon in the header to open the menu:

![Three-dot menu](/img/krill2/main/vue3/menu-tres-puntos.png)

- **Customize dashboard**: turns on edit mode.
- **Reset to default**: restores the default dashboard.

In edit mode every widget is surrounded by a dashed border:

![Edit mode](/img/krill2/main/vue3/modo-edicion.png)

- Drag the widget from the icon in its top right corner, or use the up and down arrows, to move it.
- The horizontal arrows icon changes its width.
- The red **−** button in the top left corner removes it.
- **Reset to default** restores the default layout and **Done** saves the changes and leaves edit mode.

## Widgets

The widgets shown by default are:

- **Network Summary**: colored charts with the network state, split into hosts and services and their states.
- **Host Problems**: the host problems with the greatest impact, sorted by criticality.
- **Service Problems**: the service problems with the greatest impact, sorted by criticality.
- **History Problems (Last 24h)**: problems registered by Krill in the last 24 hours.
- **Last Notifications**: the latest notifications received.

Each list has a **View all** link that opens the full view.

## Toolbar and local search

![Toolbar](/img/krill2/main/vue3/barra-herramientas.png)

The top bar contains, from left to right: the button that shows or hides the side menu, the active module, the local search, the saved-search shortcuts, the **Views** dropdown and the user menu.

The search box searches in the local view, if it allows it, or in the main view of the active module. For example, if we are on a CPE's page and run a search, it shows the list of devices and services that match the criteria.

Clicking the search box suggests filters (`alarm:`, `problem:`, `critical:`, `down:`...) that can be combined with free text:

![Search suggestions](/img/krill2/main/vue3/buscador-sugerencias.png)

::: tip
The star next to the search box saves the current search as a favorite. The bookmark icon opens a menu with the **saved bookmarks** and the **recent searches** for that view, so you can reach them faster.

![Bookmarks and recent searches](/img/krill2/main/vue3/busquedas-guardadas.png)
:::

### Views

The **Views** dropdown gives direct access to the module's views: **All resources**, **WorldMap**, **Matrix** and **Smart Tree**.

![Views](/img/krill2/main/vue3/vistas.png)

## User menu

Click the avatar in the top right corner. It first shows which user we are logged in as and, right below, Krill's applications/modules. Depending on the user's permissions, one module, several or all of them will be visible.

![User menu](/img/krill2/main/vue3/menu-usuario.png)

The modules available today are:

- **Monitoring**: [Monitoring of the network's devices and services](/krill2/monitoring/)
- **Rubik**: [Tool for managing networks shared with third parties](/krill2/rubik/)
- **Customer**: [Customers and CPEs management](/krill2/isp-customer/)
- **PBX**: [PBX management](/krill2/pbx/)
- **Radius**: [PPPoE session and IP pool control](/krill2/radius/)
- **Installer Tools**: [Installer tools](/krill2/installer-tools/)
- **Reporting**: reports
- **Logger**: [Log reports from the API and the admin panel](/krill2/logger/)
- **Admin**: [Administration and passive network inventory (NAP/CTO)](/krill2/admin/)

From this menu we can also change the language (**English** / **Español**), see the version information (**About Krill UI**) and sign out (**Close session**).

## Side menu and meta search

The side panel menu includes shortcuts to views and pages of interest.

At the very top is the meta search (**Search in Krill...**).

![Meta search](/img/krill2/main/vue3/metabuscador.png)

The meta search can relate services and hosts in the same query, making it possible to find a CPE by searching for anything related to it, whether administrative or technical data.

Below are the entries that change depending on the module in use.

![Side menu](/img/krill2/main/vue3/menu-lateral.png)

In the monitoring module, for example, it gives quick access to **Home**, the resources (**All resources**, with their **Alarms** and **Problems**), host groups, **Sonar**, unprovisioned ONUs, PON status, the map (**WorldMap**), **Matrix**, **Smart Tree**, the CWMP table, history and host events.

The button at the top left of the bar shows or hides this menu.
