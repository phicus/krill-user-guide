---
title: ISP Customer | CPEs
description: CPEs' list, creation, editing and search.
lang: en-US
prev: /krill2/isp-customer/customers
next: /krill2/isp-customer/potses
tags:
- krill2
- module
- isp
- cpes
- realm
---
# ISP Customer | CPEs

The **CPE** is the device installed at the customer's home to provide the service. Depending on the technology it has a different name:

- **GPON**: ONT
- **WiMAX**: antenna or router
- **DOCSIS**: cable modem
- **G.HN**: router

## The CPEs list

![CPEs list](/img/krill2/isp-customer/vue3/cpes.png)

Each row is a CPE. Many columns are available: name, model, serial number, MAC, customer, customer address, status, profiles (speed, line, TV, address and VoIP), fixed IP, bridge, POTS, topology, notes and creation and update dates. The column selector, at the right end of the table header, chooses which to show and the choice is remembered.

- Clicking the **CPE name** opens its page. The pencil in the **Actions** column does the same and the bin deletes it.
- The **Status** column shows with icons whether the CPE is active, has Internet access, registers its VoIP lines on an external server, is a probe and has notifications enabled. Clicking one changes it, after asking for confirmation.
- **Export to CSV** downloads the list's result.

### Searching CPEs

The search field in the top bar accepts free text and `key:value` filters. When you start typing a key, it suggests its values.

| Filter | What it looks for | Example |
| --- | --- | --- |
| `cpename` | Full CPE name | `cpename:vld0001` |
| `mac` | Full MAC | `mac:02:00:00:00:00:01` |
| `sn` | Full serial number | `sn:0123456789AB` |
| `external_id` | External ID | `external_id:ERP-VLD-000001` |
| `customer` | Numeric customer identifier | `customer:42` |

::: warning Exact match
Searches by `cpename`, `mac` and `sn` are exact: type the full value and confirm with **Enter**. The `customer` filter only accepts the customer's number, not their name.
:::

If you type something shaped like a MAC, the field suggests the `mac` filter automatically.

The filters icon next to the field opens a box with one field per filter (CPE, MAC, serial number, external ID and customer) and the **Reset filters** and **Search** buttons.

![CPE filters box](/img/krill2/isp-customer/vue3/cpes-filtros.png)

## Creating a CPE

There are two ways from the **Add new CPE** button.

### Quick creation

The arrow next to the button opens the **Quick creation** menu, a box with just the essentials:

1. **Customer**: the customer the device belongs to.
2. **Technology** and **CPE Models**.
3. **Serial number** for GPON models (12 or 16 characters, letters and digits only) or **MAC** for the rest (12 or 17 characters, hexadecimal with optional `:`).
4. **Address profile**.
5. Click **Add new CPE**.

The remaining fields are completed afterwards in the CPE's page.

### Full form

**Add new CPE** opens the empty page:

![Create a CPE](/img/krill2/isp-customer/vue3/cpe-nuevo.png)

1. Choose the **Realm** and search the **Customer** in the dropdown. If they do not exist yet, **New customer** creates them without leaving the form.
2. Choose the **Technology** and the **Model**.
3. Fill in the device identifier (serial number or MAC, depending on the model) and the profiles.
4. Click **Create**.

The customer and the model are required. After creating, the CPE's edit page opens.

## The CPE page

![CPE page](/img/krill2/isp-customer/vue3/cpe-detalle.png)

The header shows the CPE name, the customer (a button that opens their page) and the **Monitor** button, which opens the CPE in Monitoring, and **Update**, which saves the changes. The **History** tab collects the changes made to the CPE.

The **Basic Data** tab is organised in sections:

### Basic Data

| Field | What it is for |
| --- | --- |
| **Technology** and **CPE Models** | Device technology and model, grouped by manufacturer. |
| **Serial Number** | GPON: the device serial (GPON-SerialNumber). It synchronises the terminal with the OLT. |
| **DSN** | On ZTE, the serial number prefixed with `ZTE`, which links the ONT to TR-069. |
| **MAC**, **MTA/ATA MAC** and **Wan MAC** | Device addresses. For WiMAX, DOCSIS and G.HN the MAC identifies the CPE and lets it get an IP. |
| **Remote ID** | The CPE's remote identifier. Up to 30 characters. |
| **Bridge** | Puts the device in bridge mode. |
| **No reprovision** | Prevents Krill from provisioning the device again. |
| **No reconfig** | Disables configuration changes via TR-069. |
| **Expiration date** | The date on which Krill will automatically cut the CPE's Internet access. |

### Profiles

| Field | What it is for |
| --- | --- |
| **Speed profile** | The plan, defined beforehand on the OLT and in [CPE Profiles](/krill2/isp-customer/cpe-profiles.html). |
| **Line profile** | The VLAN map used when provisioning the ONT. |
| **TV profile** | Turns TV on or off in the service. |
| **VoIP profile** and **WiFi profile** | Telephony and WiFi templates. |
| **Address profile** | How the IP is assigned: *Public* (public range), *NAT* (NATed range) or *Fixed* (Krill reserves the CPE's fixed IP and does not hand it out by DHCP). |

### IP, PPPoE and WiFi

- **IP**: the **Fixed IP address** reserved for the CPE, the **Fixed IP/mask to set in LAN side** and the **Metro ethernet VLAN** if the service is Metro Ethernet.
- **PPPoE**: **User** and **Password**, if the connection works over PPPoE rather than DHCP.
- **WiFi**: the wireless network **SSID** and **Password**.

### Settings

| Option | Effect |
| --- | --- |
| **Active** | When ticked, the CPE is registered in the service. |
| **Access the internet** | When ticked, the device gets a browsing IP. |
| **Is a probe** | Marks the device as a probe. |
| **Enable notifications** | Krill reports any event of the CPE in the chat. |
| **Must register VoIP lines in external Server** | The phones register on a server other than Krill's. |

### Administrative info and map

The device's topology and location data:

- **Topology**: the CTO it is connected to or any outside plant data. On GPON, with the syntax used to identify fibres.
- **External ID**: the device identifier in another system.
- **Country**, **City**, **Locality**, **Postal Code** and **Address** of the installed device.
- **Latitude** and **Longitude**. The map proposes addresses and lets you set the position by clicking on it, as in the customer page.
- **Notes**: comments that do not affect provisioning or configuration.

### The CPE's POTS lines

If the device has phone ports, its lines are edited in the CPE's own page:

| Field | What it is for |
| --- | --- |
| **CLI** | The line's phone number (up to 16 characters). If two lines share a CLI, the form warns you. |
| **Label** | A name or identifier for the line (up to 30 characters). |
| **Context** | The [call context](/krill2/isp-customer/contexts.html). |
| **Language** | Language of the voicemail and PBX options. |
| **DTMF** | The phone's DTMF mode. |
| **SIP username** and **SIP password** | Needed only when registering on an external server. Optional when registering on Krill's PBX. |
| **PBX Ext.** | Marks the line as an extension of the virtual PBX. |
| **Voicemail password** | The voicemail password (up to 8 characters). |

## Bulk actions on several CPEs

Ticking the checkboxes of several rows shows the bulk actions:

- **Delete selected**: deletes the CPEs and also their POTS lines. It cannot be undone.
- **Set lat/long selected**: sets the same coordinates on all of them.
- **Assign address profile**: applies one address profile to all of them, after asking for confirmation.

When done, the application shows a single notice with how many were processed and how many failed.
