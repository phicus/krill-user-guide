---
title: Installer Tools | Pending Works
description: Link an ONU to a customer CPE and follow its status from the phone.
lang: en-US
prev: /krill2/installer-tools/
next: null
tags:
- krill2
- module
- installer tool
- installer-tools
- gpon
- onu
---
# Installer Tools | Pending Works

**Pending Works** is the installer's working screen. Use it to link the newly installed ONU to its customer's CPE and then follow its status to know whether the installation is correct.

![Pending Works](/img/krill2/installer-tools/vue3/pending-works.png)

## Link an ONU to a CPE

The form has four fields and an extra settings section.

1. **Select a Customer CPE.** Start typing to search among the GPON CPEs. Each result shows the CPE, the customer (with their external ID, if any), the profile, the **Address** and the **Notes**, so you can confirm it is the customer in front of you.
2. **Coordinates Confirmation.** Type the coordinates (latitude,longitude) or tap the location button (**Get coordinates**) to take the phone's. The browser will ask for permission to use the location. Coordinates are optional: if present, they are saved on the CPE.
3. **Select a Serial Number.** There are three ways:
   - Type it by hand.
   - Open the list and pick one of the unconfigured ONUs.
   - Tap the magnifier (**Search unconfigured ONUs on the OLTs**) to see the **Unconfigured ONUs** list grouped by OLT. Each ONU shows its serial number (**S/N**), its **FSP** and its **Model**. ONUs you are already watching appear disabled.

   The serial number must be 12 or 16 characters long.
4. **CPE Model.** Pick the model (each one shows its vendor and whether it is a *Router* or a *Bridge*). If you pick none, it is deduced from the ONU itself when you select its serial number.

5. Tap **Validate data**. The button stays disabled until there is a CPE and a valid serial number.

When it finishes you see **CPE updated successfully!**, the form is cleared and the CPE moves to the **CPE Watcher** list on the same screen.

### Extra settings

The collapsible **Extra settings** panel holds optional data sent along with the link:

| Field | Notes |
| --- | --- |
| **SSID** | Wi-Fi network name. At most 32 characters. |
| **Wi-Fi password** | Between 8 and 64 characters. |
| **DSN** | It cannot be the same as the serial number. |
| **Topology (NAP)** | Only shown if your user has access to the GIS module. It lets you search the NAP by name or pick it on a map centred on your location. |

::: warning Leaving with work half done
If you have picked a CPE or a serial number and leave the screen without validating, the application asks for confirmation before discarding your work.
:::

## Follow a linked CPE

After validating, the device appears in **CPE Watcher**, waiting for data. Once it arrives, the list shows for each one:

- A status indicator: a coloured dot if the device is online (the colour reflects the TxRx level) or an alert icon if there is a problem.
- The CPE name, its serial number (**S/N**) and its IP.
- The registration on the OLT (**Reg**).
- The optical levels (**TxRx**).
- The **Uptime**, when the device is online.

This data lets the technician know whether anything else needs to be done on the installation. The refresh button on the card reloads the status of all the devices.

The three-dot menu of each CPE offers:

| Action | What it does |
| --- | --- |
| **CPE Monitor** | Opens the CPE in Monitoring. |
| **Unlink** | Unprovisions the device and removes its serial number, so you can start over with another ONU. It asks for confirmation (**Yes, Unlink**) and the CPE disappears from the list. |
| **Remove CPE watcher** | Removes the CPE from your watch list without touching the device. It asks for confirmation (**Yes, remove**). |

::: tip Replacing a faulty ONU
If the ONU does not work and must be replaced: **Unlink** the CPE, then repeat the link with the serial number of the new ONU.
:::

Later you can see more monitoring data or edit the CPE in its [ISP Customer](/krill2/isp-customer/cpes.html) record.

## Errors

If something fails (loading the data, getting the coordinates, saving the CPE), a red notice appears with the reason and a **Retry** button that repeats the operation. If Krill rejects any data, the reason is shown in that same notice.
