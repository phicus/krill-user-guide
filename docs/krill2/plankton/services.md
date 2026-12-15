---
title: Plankton | GPON services
description: List of GPON services, service page, timeline and diagnostics.
lang: en-US
prev: /krill2/plankton/
next: null
tags:
- krill2
- module
- plankton
- gpon
- diagnostics
---
# Plankton | GPON services

This screen lists Plankton's GPON services and lets you open each one's history and diagnostics.

## The services list

| Column | Content |
| --- | --- |
| **Administrative ID** | The service identifier. Click it to open its page. |
| **External ID** | Identifier in the external system (for example the CRM). |
| **OLT** | The OLT where the service is. Click the tag to filter the list to the services on that OLT. |
| **F/S/P · ONU** | Physical position: frame, slot and port of the OLT, and ONU number. |
| **Template** | The service's provisioning template. |
| **Remote ID** | Remote identifier. Hidden by default. |
| **State** | Service state, colour-coded. |
| **Created** | Creation date. Hidden by default. |
| **Updated** | How long ago it was last updated. |

The column selector, in the right corner of the header, lets you show or hide columns. The list cannot be re-sorted: rows come in creation order.

### Search and filter

- **State.** The drop-down in the page bar filters by state and shows how many services are in each.
- **OLT.** Click the OLT tag of a row to see only that OLT's services.
- **Search box in the top bar.** Free text searches the administrative ID, external ID, OLT, Remote ID, state and template. It also accepts exact `key:value` filters: `state`, `olt_code`, `administrative_id`, `external_id`, `remote_id`, `template`, `frame`, `slot`, `port` and `onu_id` (the last four take numbers only).
- **Clear filters** appears when any filter is active and removes them all.

### Preview

Clicking a row (outside the administrative ID) opens the service in a side panel, with the same tabs as the full page, without leaving the list. While the panel is open the table shrinks to the OLT, position and state columns. The service name in the panel header opens the full page.

## The service page

When you open a service, the header shows its administrative ID, its state, its external ID (copied when clicked) and two buttons: **Run diagnostics**, which opens the diagnostics tab (only if the service is active), and **Reload service**.

The page has three tabs.

### Overview

- **Reason for the state**: if the service has one recorded, it is shown in a blue box.
- **Details**: administrative ID, external ID, OLT, F/S/P · ONU, template, Remote ID, creation and update dates, and Plankton ID.
- **Current provision**: what is provisioned on the ONU now: **Label**, **GEM**, **VLAN → user VLAN**, **Tag**, **Traffic in / out**, **Priority** and the number of service ports. If no event has provisioned the service yet, it says so.

### Timeline

Shows the service's events, newest first: **Provision**, **Reprovision** and **Unprovision**. Each event shows its action (**Create**, **Change** or **Cancel**) and its state (**Acknowledged**, **Pending**, **Completed**, **Rejected** or **Failed**).

For each change, the timeline retrieves from the API log the **parameters sent** by the user who made it, with the HTTP code and response time. Each parameter shows its new value (**changed to**) or that it did not change (**unchanged**). This tells you who changed what and why a change went wrong.

Some situations are flagged explicitly:

- If the change is older than the start of the API log, it says no parameters are available.
- If the call is not in the log, it says so too.
- **Calls without event** are API calls that produced no event on the service; they are shown separately.
- If the API log cannot be read, the changes are shown without their parameters.

::: tip
The detail of the requests is also available in [Logger | API Reports](/krill2/logger/api-reports.html).
:::

### Diagnostics

The **Diagnostics** tab runs tests on the OLT for that service.

::: warning Active services only
Plankton only runs tests on **Active** services. In any other state, the tab says so ("Diagnostics need an Active service") and does not let you run anything.
:::

To run a test:

1. Under **Diagnostic tests**, pick the **Test** from the drop-down.
2. If the test needs extra input, a field appears to enter it:
   - **Administrative IDs**: separate them with commas, spaces or semicolons.
   - **ONU serial number**: the one printed on the ONU.
3. Click **Run**. While it runs, the elapsed time is shown (**Running… n s**).
4. The result appears under **Results**, with **OK** and how long it took, or **Error** with the code and the reason, if Plankton gives one. Results are shown as a list of fields and stay until you reload the page.

The ONU password, if the test returns it, is hidden. To see it, click **Show ONU password** (and **Hide ONU password** to cover it again).

#### Available tests

| Test | What it does |
| --- | --- |
| **ONU state and optical power** | ONU state and the optical power levels at the OLT and at the ONU. |
| **PON and ONU state** | PON and ONU state, the last state change and the fibre length. |
| **Last ONU registration and drop** | When the ONU last registered and last went down, and why. |
| **PON state and errors** | PON state and its errors over the last 15 minutes and the last day. |
| **Provisioning data** | OLT, model, software version, position and VLAN. |
| **ONU equipment** | ONU type, hardware and software versions, serial number and traffic profiles. |
| **Check the ONU on the OLT** | Checks that the ONU is configured on the OLT. |
| **PON problems** | Looks for problems on the PON by comparing this service with others. Asks for the **Administrative IDs**. |
| **CTO services state** | State of the services of a CTO. Asks for the **Administrative IDs**. |
| **Find an ONU by serial number** | Looks for an ONU by its serial number. Asks for the **ONU serial number**. |
| **Active TV channels** | Active IPTV channels and multicast streams. |
| **IGMP statistics** | IGMP statistics of the service. |
| **IGMP snooping** | IGMP snooping statistics on the OLT. |
| **Check TV on the OLT** | Checks the TV configuration on the OLT. |
| **Reboot the ONU** | Reboots the ONU. **Changes the network.** |
| **Reset IGMP statistics** | Sets the IGMP statistics on the OLT back to zero. **Changes the network.** |

#### Tests that change the network

Two tests are flagged with a warning (**Changes the network**) and ask for confirmation before running; the button becomes **Run…**:

- **Reboot the ONU**: the ONU restarts and the customer has no service until it is back up. Confirm with **Reboot the ONU**.
- **Reset IGMP statistics**: the service's IGMP counters on the OLT go back to zero and their values are lost. Confirm with **Reset counters**.

::: danger Before rebooting an ONU
Rebooting the ONU cuts the customer's service. Do it only when needed and, if possible, let the customer know.
:::
