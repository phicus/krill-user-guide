---
title: Monitoring | CPE page
description: Technical page of the CPE
lang: en-US
prev: /krill2/monitoring/host
next: /krill2/monitoring/search
tags:
- krill2
- module
- monitoring
- cpe
- services
---
# Monitoring | CPE page

[[toc]]

**Support**-oriented view for a CPE managed by TR-069. It gathers the information from the Krill services, in real time and with history, and it is where the actions on the customer's device are launched.

![MonitoringCPE](/img/krill2/monitoring/vue3/cpe-overview.png)

The page has **six tabs** in the left menu. The `?tab=` URL parameter allows linking directly to one of them.

| Tab | Contents |
|---|---|
| Overview | Basic information, services and timeline |
| Settings | Device settings, including WiFi radio settings |
| Devices | Devices connected by LAN and WiFi |
| Diagnostics | Ping, DNS, speed test, traceroute and WiFi site survey |
| Graphs | CPE metrics, with real-time graphs |
| Extra actions | Only appears if actions are configured |

::: tip
The Devices, Diagnostics and Graphs tabs are **disabled** if the CPE does not offer data for them. Diagnostics is also disabled if the ACS does not respond to ping.
:::

## Header and actions

The header shows the state of the CPE, the associated phone (POTS) and the links to *Tasks*, *History* and *Timeline*. The dropdown with the CPE name gives access to:

- **Uptime**: time it has been operating without interruption since its last reboot.
- **View CPE check info**: shows the check information in a side panel.
- **Copy CPE name**: copies the device name to the clipboard.
- **Reboot**: reboots the ONT.
- **Unprovision**: unprovisions the ONT; removes its service ports from the OLT.
- **Reprovision**: reprovisions the ONT; removes its service ports and inserts them again.
- **Factory**: resets the ONT to factory settings.
- **Reconfig**: reconfigures the ONT with an ACS session.
- **CPE Edition**: opens the Customer part of the CPE in another tab.
- **Show in worldmap**: opens in another tab a search with that CPE in the [WorldMap](/krill2/monitoring/worldmap).
- **CDR Table**: filters the calls of the phone associated with the CPE.
- **CWMP Table**: filters the [TR-069 sessions](/krill2/monitoring/cwmp-table) of the CPE.

## Overview

The overview groups on a single screen:

- The registration **state** and the CPE's **services** as colored chips.
- The **customer** data (name, address and notes), when the CPE is associated with one.
- A diagram of the **device** with its ports, the 2.4 and 5 GHz WiFi networks (SSID) and the Internet/CPE switch.
- The **OLT and port** it is registered to, the speed profile and the registration tags.
- The technical data (model, serial number, distance to the OLT), the IPs and the real-time **bandwidth** and **Tx/Rx** graphs.

### Service timeline

Each CPE can have several services, which include the latest output messages and their metrics (when available). They are drawn in a timeline with the history of each one, adding the important events (IP changes, provisioning events).

This is a list of the most commonly used services grouped by technology:

**GPON**:
* **dhcp**: Returns the IP information (only if the IP has been managed internally by the Phicus DHCP server)
* **pppoe/ipoe**: Gets the Radius accounting information (only if the session has been provided internally by the Phicus Radius server)
* **provision**: Returns the registration information (only if provisioning is done by Krill)
* **qos**: Gets the quality of service, SNR (signal-to-noise ratio) and other parameters (only if Krill monitors the QoS of the CPE)
* **tr069**: Returns the ACS session information (only if the CPE implements the TR069 protocol)
* **txrx**: Gets the signal transmission and reception parameters
* **voice[X]**: Related to the PBX registration (only if the CPE has voice support; [X] is related to the POTS port number)

**DOCSIS**:
* **docsis**: Gets the invalid channels for downstream/upstream.
* **dhcp**: Returns the IP information (only if the IP has been managed internally by the Phicus DHCP server)
* **downstream**: Returns the downstream signal levels
* **provision**: Returns the registration information (only if provisioning is done by Krill)
* **qos**: Gets the quality of service, SNR (signal-to-noise ratio) and other parameters (only if Krill monitors the QoS of the CPE)
* **tr069**: Returns the ACS session information (only if the CPE implements the TR069 protocol)
* **upstream**: Returns the upstream signal levels
* **voice[X]**: Related to the PBX registration (only if the CPE has voice support; [X] is related to the POTS port number)

**G.HN**:
* **dhcp**: Returns the IP information (only if the IP has been managed internally by the Phicus DHCP server)
* **pppoe**: Gets the Radius accounting information (only if the session has been provided internally by the Phicus Radius server)
* **qos**: Gets the quality of service, SNR (signal-to-noise ratio) and other parameters (only if Krill monitors the QoS of the CPE)
* **setup**: Returns the cable length and the SNR (signal-to-noise ratio)
* **tr069**: Returns the ACS session information (only if the CPE implements the TR069 protocol)
* **voice[X]**: Related to the PBX registration (only if the CPE has voice support; [X] is related to the POTS port number)

**WIMAX**:
* **dhcp**: Returns the IP information (only if the IP has been managed internally by the Phicus DHCP server)
* **info**: Gets the CPE model and the firmware version
* **downstream**: Returns the downstream signal levels
* **pppoe**: Gets the Radius accounting information (only if the session has been provided internally by the Phicus Radius server)
* **qos**: Gets the quality of service, SNR (signal-to-noise ratio) and other parameters (only if Krill monitors the QoS of the CPE)
* **radio**: Gets the airtime of the signal and the upload and download data
* **setup**: Returns the distance to the AP as well as the UP time
* **tr069**: Returns the ACS session information (only if the CPE implements the TR069 protocol)
* **upstream**: Returns the upstream signal levels
* **voice[X]**: Related to the PBX registration (only if the CPE has voice support; [X] is related to the POTS port number)

## Settings

Allows configuring the WiFi channels, the transmission power, the channel change and the settings of each SSID. The WANs obtained from provisioning and from the ACS service are also shown.

## Devices

Devices connected to the CPE by LAN and WiFi, with their name, frequency band, SSID, IP, MAC, etc. The *Refresh devices* button asks the device for an updated list; the date indicates when it was last requested.

## Diagnostics

If the CPE allows it, tests can be launched for a quick diagnosis of the customer's connection and WiFi:

- **Ping**, choosing which IP to ping from the device.
- **DNS**, choosing the target to resolve.
- **Speed test**, to check the speed of the service.
- **Traceroute**.
- **WiFi site survey**, to see the occupancy of the networks and the noise on the antennas' channels.

## Graphs

Bandwidth carried, Tx/Rx, attenuation, pondesv and any other metric of the CPE, with history and date selection. The graphs can be shown in real time.

## Extra actions

Only appears if actions are configured for the CPE, for example choosing between two nearby Albentia base stations to distribute customers evenly, or selecting the firmware update file on Linksys CPEs.
