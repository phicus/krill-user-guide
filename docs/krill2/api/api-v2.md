---
title: API v2
description: REST API v2 Overview.
lang: en-US
sidebar: auto
sidebarDepth: 2
prev: null
next: postman
tags:
- krill2
- api
---

# REST API v2 Overview

## Introduction

The [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) API v2 allows you to manage Krill resources and objects through HTTP requests.

You can check the technical definitions in [Swagger](https://apikrill.phicus.es/swagger/v2/).

## Migrating from API v1

`APIv1` will remain active for a while... but you should adapt your API client to the new `V2` version.

In this section we assume you are already using `APIv1` to manage the `CPE`, `CUSTOMER` and `POTSES` resources.

Some tips to speed up the migration:
- The prefix for all URLs changes from `/api` to `/api/v2`.
- All resources are now under an app.
- Most resources are now paginated.
- You will most likely need to access via HTTPS instead of HTTP.
- If you need it, access is now possible via [OAuth](https://oauth.net/). If you are interested, contact the Phicus team.

## Listing CPEs, Customers and POTSes.

With API v1:

```bash
GET api/cpes/?sn=0000deadbeef0000

HTTP/1.1 200 OK
Access-Control-Allow-Credentials: True
Access-Control-Allow-Headers: *
Access-Control-Allow-Methods: *
Access-Control-Allow-Origin: *
Access-Control-Expose-Headers: *
Allow: GET, POST, HEAD, OPTIONS
Connection: keep-alive
Content-Length: 876
Content-Type: application/json
Date: Wed, 18 Jan 2023 08:36:36 GMT
Referrer-Policy: same-origin
Server: nginx/1.18.0 (Ubuntu)
Vary: Accept, Cookie
X-Content-Type-Options: nosniff
X-Frame-Options: DENY

[
    {
        "access": true,
        "active": true,
        "address": "",
        "address_profile": null,
        "bridge": false,
        "city": "",
        "country": null,
        "cpename": "pim0350",
        "created": "2022-12-17T23:00:01+01:00",
        "customer": 27,
        "disable_provision": false,
        "disable_reconfig": false,
        "dsn": null,
        "enable_notifications": false,
        "expiration_date": null,
        "external_id": null,
        "external_voip": false,
        "fixed_address": null,
        "has_tr069": true,
        "id": 350,
        "internal_id": "pim0350",
        "lan_cidr": null,
        "latitude": null,
        "line_profile": null,
        "longitude": null,
        "mac": null,
        "me_vlan": null,
        "model": "HG8245H",
        "mtamac": null,
        "notes": "",
        "postalcode": null,
        "pppoe_password": "",
        "pppoe_username": null,
        "probe": false,
        "profile": 7,
        "realm": "pim",
        "remote_id": null,
        "sn": "0000deadbeef0000",
        "tech": "gpon",
        "tech_updated": null,
        "topology": "",
        "tv_profile": null,
        "updated": "2022-12-17T23:00:01+01:00",
        "voip_profile": null,
        "wanmac": null,
        "wifi_password": "",
        "wifi_profile": null,
        "wifi_ssid": ""
    }
]
```

With v2:

```bash
GET api/v2/isp/cpes/?sn=0000deadbeef0000

HTTP/1.1 200 OK
Access-Control-Allow-Credentials: True
Access-Control-Allow-Headers: *
Access-Control-Allow-Methods: *
Access-Control-Allow-Origin: *
Access-Control-Expose-Headers: *
Allow: GET, POST, HEAD, OPTIONS
Connection: keep-alive
Content-Length: 1704
Content-Type: application/json
Date: Wed, 18 Jan 2023 08:36:49 GMT
Referrer-Policy: same-origin
Server: nginx/1.18.0 (Ubuntu)
Vary: Accept, Cookie
X-Content-Type-Options: nosniff
X-Frame-Options: DENY

{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "_links": {
                "actions": {
                    "diagnostic": "/api/v2/cpes/350/cwmp_diagnostic",
                    "factory": "/api/v2/cpes/350/factory",
                    "reboot": "/api/v2/cpes/350/reboot",
                    "reconfig": "/api/v2/cpes/350/reconfig",
                    "reprovision": "/api/v2/cpes/350/reprovision",
                    "unprovision": "/api/v2/cpes/350/unprovision"
                },
                "links": {
                    "cdrs": "/api/v2/cpes/350/events?type=cdr",
                    "customer": "/api/v2/cpes/350/customer",
                    "cwmp_info": "/api/v2/cpes/350/cwmp_info",
                    "events": "/api/v2/cpes/350/events",
                    "info": "/api/v2/cpes/350/info",
                    "links": "/api/v2/cpes/350/links",
                    "logs": "/api/v2/cpes/350/logs",
                    "model": "/api/v2/cpes/350/model",
                    "potses": "/api/v2/cpes/350/potses",
                    "profile": "/api/v2/cpes/350/profile"
                }
            },
            "_services": [
                "provision",
                "txrx",
                "dhcp",
                "tr069"
            ],
            "access": true,
            "active": true,
            "address": "",
            "address_profile": null,
            "avatar": "HG4201",
            "bridge": false,
            "city": "",
            "country": null,
            "cpename": "pim0350",
            "created": "2022-12-17T23:00:01+01:00",
            "customer": 27,
            "disable_provision": false,
            "disable_reconfig": false,
            "dsn": null,
            "enable_notifications": false,
            "expiration_date": null,
            "external_id": null,
            "external_voip": false,
            "fixed_address": null,
            "has_tr069": true,
            "id": 350,
            "internal_id": "pim0350",
            "is_router": true,
            "lan_cidr": null,
            "latitude": null,
            "line_profile": null,
            "longitude": null,
            "mac": null,
            "me_vlan": null,
            "model": "HG8245H",
            "mtamac": null,
            "notes": "",
            "postalcode": null,
            "pppoe_password": "",
            "pppoe_username": null,
            "probe": false,
            "profile": 7,
            "realm": "pim",
            "remote_id": null,
            "sn": "0000deadbeef0000",
            "tech": "gpon",
            "tech_updated": null,
            "topology": "",
            "tr069": true,
            "tv_profile": null,
            "updated": "2022-12-17T23:00:01+01:00",
            "voip_profile": null,
            "wanmac": null,
            "wifi_password": "",
            "wifi_profile": null,
            "wifi_ssid": ""
        }
    ]
}

```

The URL and pagination changes in the responses for `customers` and `potses` are the same.

## Hierarchy

The Krill REST API is organized under `https://<hostname>/api/v2/`. The URL structure is divided by application or module, accessed from the initial/root module, for example: isp, pbx, monitoring, auth, me, installer, oratio, gpon, docsis, rubik, acs, tagger, kermit and logger. Each application exposes different resources.

## Endpoints

### CRM

Endpoint: `/api/v2/isp`

In this endpoint you can list, create, modify and delete the objects the CRM manages: Customers, CPEs, POTSes.

Example endpoints:
 - `GET /api/v2/isp/cpes/` — list/search CPEs
 - `GET /api/v2/isp/customers/{id}/` — get a customer
 - `GET /api/v2/isp/cpes/{id}/reboot/` — reboot a CPE

#### Filtering attributes

```bash
GET api/v2/isp/cpes/74/?attrs=id,cpename

HTTP/1.1 200 OK
Access-Control-Allow-Credentials: True
Access-Control-Allow-Headers: *
Access-Control-Allow-Methods: *
Access-Control-Allow-Origin: *
Access-Control-Expose-Headers: *
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Connection: keep-alive
Content-Length: 29
Content-Type: application/json
Date: Wed, 18 Jan 2023 08:53:01 GMT
Referrer-Policy: same-origin
Server: nginx/1.18.0 (Ubuntu)
Vary: Accept, Cookie
X-Content-Type-Options: nosniff
X-Frame-Options: DENY

{
    "cpename": "pim0074",
    "id": 74
}
```

#### Joins

```bash
GET api/v2/isp/cpes/74/?attrs=id&joins=customer,potses

HTTP/1.1 200 OK
Access-Control-Allow-Credentials: True
Access-Control-Allow-Headers: *
Access-Control-Allow-Methods: *
Access-Control-Allow-Origin: *
Access-Control-Expose-Headers: *
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Connection: keep-alive
Content-Length: 327
Content-Type: application/json
Date: Wed, 18 Jan 2023 08:54:07 GMT
Referrer-Policy: same-origin
Server: nginx/1.18.0 (Ubuntu)
Vary: Accept, Cookie
X-Content-Type-Options: nosniff
X-Frame-Options: DENY

{
    "customer": {
        "address": "Calle Bolivia nº 21 3ºB",
        "city": "Coslada, Madrid",
        "comment": "",
        "country": "Spain",
        "created": "2019-11-08T15:57:08+01:00",
        "external_id": null,
        "id": 65,
        "latitude": null,
        "longitude": null,
        "name": "Incredulo",
        "postalcode": null,
        "realm": "pim",
        "surname": "Trotamundos",
        "updated": "2019-11-08T15:57:08+01:00"
    },
    "id": 74,
    "potses": [
        {
            "cli": null,
            "context": null,
            "contextname": null,
            "custom_digitmap": null,
            "dtmf": "auto",
            "id": 138,
            "label": null,
            "language": null,
            "lineid": "pim0074-1",
            "order": 1,
            "password": null,
            "pbx_extension": false,
            "username": null,
            "voicemail": false,
            "voicemail_password": null
        },
        {
            "cli": null,
            "context": null,
            "contextname": null,
            "custom_digitmap": null,
            "dtmf": "auto",
            "id": 139,
            "label": null,
            "language": null,
            "lineid": "pim0074-2",
            "order": 2,
            "password": null,
            "pbx_extension": false,
            "username": null,
            "voicemail": false,
            "voicemail_password": null
        }
    ]
}
```

#### Pagination

```bash
GET api/v2/isp/cpes/?attrs=id&offset=42&limit=3
HTTP/1.1 200 OK
Access-Control-Allow-Credentials: True
Access-Control-Allow-Headers: *
Access-Control-Allow-Methods: *
Access-Control-Allow-Origin: *
Access-Control-Expose-Headers: *
Allow: GET, POST, HEAD, OPTIONS
Connection: keep-alive
Content-Length: 202
Content-Type: application/json
Date: Wed, 18 Jan 2023 08:56:13 GMT
Referrer-Policy: same-origin
Server: nginx/1.18.0 (Ubuntu)
Vary: Accept, Cookie
X-Content-Type-Options: nosniff
X-Frame-Options: DENY

{
    "count": 158,
    "next": "http://pre1:4280/api/v2/isp/cpes/?attrs=id&limit=3&offset=45",
    "previous": "http://pre1:4280/api/v2/isp/cpes/?attrs=id&limit=3&offset=39",
    "results": [
        {
            "id": 119
        },
        {
            "id": 121
        },
        {
            "id": 123
        }
    ]
}
```

### PBX management

Endpoint: `/api/v2/pbx`

In this endpoint you can list, create, modify and delete the objects related to the PBXv: (pbxs, recepcionists, groups, queues, ddis, schedules, holidays).

Example endpoints:
 - `GET /api/v2/pbx/pbxs/` — list PBXs
 - `GET /api/v2/pbx/customers/{customerId}/pbxs/{pbxId}/ddis/` — manage the DDIs of a PBX
 - `GET /api/v2/pbx/customers/{customerId}/pbxs/{pbxId}/queues/` — manage the call queues of a PBX

### Host and service monitoring

Endpoint: `/api/v2/monitoring`

- Get the current state of the hosts and services monitored by Krill
- Change history of hosts and services
- Datasets with the graphs generated by monitoring
- Perform actions such as reschedule, checks, etc.

Example endpoints:
 - `GET /api/v2/monitoring/search/` — search hosts/services by state or attributes
 - `GET /api/v2/monitoring/hosts/{hostname}/` — current state of a host
 - `GET /api/v2/monitoring/graphs/` — graphs of monitored metrics

### RADIUS management

Endpoint: `/api/v2/oratio`

PPPoE sessions and information about the state of IP pools.

Example endpoints:
 - `GET /api/v2/oratio/accounting/` — active/historical PPPoE sessions
 - `GET /api/v2/oratio/pools/{poolName}/stats/` — usage statistics of an IP pool
 - `GET /api/v2/oratio/accounting/{acctuniqueid}/disconnect/` — disconnect a PPPoE session

### GPON provisioning

Endpoint: `/api/v2/gpon`

Real-time information about provisioned OLTs, PONs and ONUs.

Example endpoints:
 - `GET /api/v2/gpon/unconfigured/` — list unconfigured ONUs pending provisioning
 - `POST /api/v2/gpon/unconfigured/{id}/enable/` — provision (enable) an unconfigured ONU
 - `GET /api/v2/gpon/olts/{oltId}/frames/{frame}/slots/{slot}/ports/{port}/onus/status/` — ONU status on a specific port of an OLT

### DOCSIS management

Endpoint: `/api/v2/docsis`

Technical information about CMTSs, MAC domains and fiber nodes.

### Rubik resources

Endpoint: `/api/v2/rubik`

In this endpoint you can query, create, modify and delete Rubik objects (Addresses, Services, Tickets), for integration with an external CRM.

Example endpoints:
 - `GET /api/v2/rubik/services/` — list/manage services
 - `GET /api/v2/rubik/tickets/` — list/manage tickets
 - `POST /api/v2/rubik/verify/` — check coverage for an address

### Authentication

Endpoint: `/api/v2/auth`

Login (including the Google and Microsoft OAuth providers) and token retrieval/renewal to authenticate against the API.

Example endpoints:
 - `POST /api/v2/auth/login/` — login with username and password
 - `POST /api/v2/auth/refresh/` — renew the access token
 - `GET /api/v2/auth/user/` — get the current authenticated user

### User session

Endpoint: `/api/v2/me`

Information about the apps available to the authenticated user.

Example endpoint:
 - `GET /api/v2/me/apps/` — apps available to the current user

### Installer

Endpoint: `/api/v2/installer`

Restricted view of CPEs and unconfigured GPON ONUs, intended for field installers.

Example endpoints:
 - `GET /api/v2/installer/cpes/{id}/` — CPE details
 - `GET /api/v2/installer/cpes/{id}/info/` — live information of a CPE
 - `GET /api/v2/installer/gpon/unconfigured/` — ONUs pending installation

### ACS (TR-069 management)

Endpoint: `/api/v2/acs`

Query and management of CPEs via TR-069: WAN/LAN/WiFi configuration, reboot, factory reset, diagnostics (ping, traceroute, speedtests, etc.) and access to raw parameters.

Example endpoints:
 - `GET /api/v2/acs/devices/{id}/` — device details
 - `GET /api/v2/acs/devices/{id}/tasks/` — TR-069 tasks queued/executed for the device
 - `GET /api/v2/acs/devices/{id}/wifi/radios/` — information about the device's WiFi radios

### Tagger

Endpoint: `/api/v2/tagger`

Create and manage tags that can be linked to other Krill objects.

Example endpoints:
 - `GET /api/v2/tagger/tags/` — list/create tags
 - `GET /api/v2/tagger/links/` — objects linked to a tag

### IP leases

Endpoint: `/api/v2/kermit`

IPv4 and IPv6 lease information.

Example endpoints:
 - `GET /api/v2/kermit/ipv4-leases` — list IPv4 leases
 - `GET /api/v2/kermit/ipv6-leases` — list IPv6 leases

### Logger

Endpoint: `/api/v2/logger`

API request logs and administration action logs.

Example endpoints:
 - `GET /api/v2/logger/api-request-logs/` — API request logs
 - `GET /api/v2/logger/admin-logs/` — administration action logs


#### API query examples

### Get the CPEs with a pondesv greater than or equal to 2

```bash
http --stream -a usuario:contraseña krill.phicus.es:4780/api/v2/monitoring/search type==Service perfdata.pondesv__gt==2 -->
 {
            "attrs": {
                "acknowledged": 0,
                "acknowledgement": 0,
                "address": "",
                "alarm": 0,
                "business_impact": 1,
                "check_attempt": 1,
                "check_command": "check_txrx",
                "check_interval": 604800,
                "check_period": "",
                "downtime": 0,
                "downtime_depth": 0,
                "downtimed": 0,
                "enable_active_checks": 0,
                "enable_passive_checks": 1,
                "flap_detection_enabled": 0,
                "handled": 1,
                "has_been_checked": 1,
                "host_name": "cpe25365",
                "is_flapping": 0,
                "last_check": "2025-08-07T20:47:57.982000-05:00",
                "last_hard_state": 0,
                "last_hard_state_change": "2025-08-06T20:48:05-05:00",
                "last_state_change": "2025-08-06T20:48:05-05:00",
                "latency": 982,
                "long_output": null,
                "max_check_attempts": 1,
                "next_check": "2025-08-14T20:47:57.982000-05:00",
                "output": "pondesv=2.32 > 2.00!",
                "perfdata": [
                    {
                        "critical": -8.0,
                        "max": 5.0,
                        "min": -49.0,
                        "name": "dnrx",
                        "uom": "",
                        "value": -21.55,
                        "warning": -11.0
                    },
                    {
                        "critical": 16.0,
                        "max": 15.0,
                        "min": -10.0,
                        "name": "uptx",
                        "uom": "",
                        "value": 2.67,
                        "warning": 15.0
                    },
                    {
                        "critical": -9.0,
                        "max": 5.0,
                        "min": -49.0,
                        "name": "uprx",
                        "uom": "",
                        "value": -24.95,
                        "warning": -12.0
                    },
                    {
                        "critical": 50.0,
                        "max": 60.0,
                        "min": 1.0,
                        "name": "dnatt",
                        "uom": "",
                        "value": 26.61,
                        "warning": 30.0
                    },
                    {
                        "critical": 50.0,
                        "max": 60.0,
                        "min": 1.0,
                        "name": "upatt",
                        "uom": "",
                        "value": 27.62,
                        "warning": 30.0
                    },
                    {
                        "critical": 4.0,
                        "max": 10.0,
                        "min": -10.0,
                        "name": "pondesv",
                        "uom": "",
                        "value": 2.32,
                        "warning": 2.0
                    }
                ],
                "problem": 1,
                "retry_interval": 60,
                "service_name": "txrx",
                "severity": 1056,
                "state": 1,
                "state_long": "warning",
                "state_type": 1,
                "vars": {
                    "administrative_info": {
                        "access": false,
                        "actions": [
                            "diagnostic",
                            "factory",
                            "reboot",
                            "reconfig",
                            "reprovision",
                            "unprovision"
                        ],
                        "active": true,
                        "address": "",
                        "address_profile": null,
                        "customer_address": "",
                        "customer_external_id": "",
                        "customer_name": "",
                        "external_voip": false,
                        "id": 25365,
                        "latitude": 10.414488,
                        "line_profile": "residential",
                        "longitude": -75.502681,
                        "model": "G-0425G-C",
                        "potses": [],
                        "profile_downstream": "400M",
                        "profile_name": "400 MB",
                        "profile_upstream": "400M",
                        "realm": "cpe",
                        "services": [
                            "dhcp",
                            "provision",
                            "tr069",
                            "txrx"
                        ],
                        "sn": "414c434cfcc55390",
                        "tech": "gpon",
                        "tr069": true,
                        "vendor": "ALCL"
                    },
                    "business_impact": 1,
                    "cpe_registration_host": "OLT1",
                    "cpe_registration_id": "0/7/7-35",
                    "cpe_registration_state": "dyinggasp",
                    "cpe_registration_tags": "OLT01-0/7/7",
                    "model": "G-0425G-C",
                    "search": " ",
                    "type": "cpe",
                    "vendor": "ALCL"
                }
            },
            "joins": {},
            "meta": {},
            "name": "cpe25365!txrx",
            "type": "Service"
        },
```

### Find CPEs with problems
```bash
http --stream -a usuario:contraseña krill.phicus.es:4780/api/v2/monitoring/search type==Service perfdata.pondesv__gt==2 | jq '.results[] | {cpe: .name, olt: .attrs.vars.cpe_registration_host}'
{
  "cpe": "cpe41385!txrx",
  "olt": "OLT04"
}
{
  "cpe": "cpe7819!txrx",
  "olt": "OLT03"
}
{
  "cpe": "cpe0482!txrx",
  "olt": "OLT03"
}
```

### Devices with a Tx/Rx alarm

```bash
krill.phicus.es:4780/api/v2/monitoring/search type==Host regstate==alarmhttp --stream -a usuario:contraseña
 {
            "attrs": {
                "acknowledged": 0,
                "acknowledgement": 0,
                "address": "",
                "alarm": 1,
                "business_impact": 1,
                "check_attempt": 1,
                "check_command": "check_cpe",
                "check_interval": 86400,
                "check_period": "",
                "downtime": 0,
                "downtime_depth": 0,
                "downtimed": 0,
                "enable_active_checks": 1,
                "enable_passive_checks": 1,
                "flap_detection_enabled": 0,
                "handled": 0,
                "has_been_checked": 1,
                "host_name": "cpe13812",
                "is_flapping": 0,
                "last_check": "2025-08-08T06:27:09.854000-05:00",
                "last_hard_state": 0,
                "last_hard_state_change": "2025-08-07T17:07:06-05:00",
                "last_state_change": "2025-08-07T17:07:06-05:00",
                "latency": 854,
                "long_output": null,
                "max_check_attempts": 1,
                "next_check": "2025-08-09T06:27:09.854000-05:00",
                "output": "alarm/losi/offline OLT01:0/13/6-6 0.0.0.0",
                "perfdata": [
                    {
                        "critical": null,
                        "max": null,
                        "min": null,
                        "name": "dnbw",
                        "uom": "",
                        "value": 0.0,
                        "warning": null
                    },
                    {
                        "critical": null,
                        "max": null,
                        "min": null,
                        "name": "upbw",
                        "uom": "",
                        "value": 0.0,
                        "warning": null
                    }
                ],
                "problem": 1,
                "retry_interval": 60,
                "service_name": "",
                "severity": 2112,
                "state": 1,
                "state_long": "down",
                "state_type": 1,
                "vars": {
                    "administrative_info": {
                        "access": true,
                        "actions": [
                            "diagnostic",
                            "factory",
                            "reboot",
                            "reconfig",
                            "reprovision",
                            "unprovision"
                        ],
                        "active": true,
                        "address": "",
                        "address_profile": "nat",
                        "customer_address": "",
                        "customer_external_id": "30116",
                        "customer_name": "",
                        "external_voip": false,
                        "id": 13812,
                        "latitude": 10.415303,
                        "line_profile": "residential",
                        "longitude": -75.457082,
                        "model": "EG8145V5",
                        "potses": [],
                        "profile_downstream": "400M",
                        "profile_name": "400 MB",
                        "profile_upstream": "400M",
                        "realm": "cpe",
                        "services": [
                            "dhcp",
                            "provision",
                            "tr069",
                            "txrx"
                        ],
                        "sn": "4857544316d237a1",
                        "tech": "gpon",
                        "tr069": true,
                        "vendor": "Huawei"
                    },
                    "business_impact": 1,
                    "cpe_registration_host": "OLT01",
                    "cpe_registration_id": "0/13/6-6",
                    "cpe_registration_state": "alarm",
                    "cpe_registration_tags": "OLT01-0/13/6",
                    "model": "EG8145V5",
                    "search": "",
                    "type": "cpe",
                    "vendor": "Huawei"
                }
            },
            "joins": {},
            "meta": {},
            "name": "cpe13812",
            "type": "Host"
        },
```

### Check alarmed CPEs on a specific OLT

```bash
http --stream -a usuario:contraseña krill.phicus.es:4780/api/v2/monitoring/search type==Host regstate==alarm regtag==CAR-OLT02-0/3/9
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "attrs": {
                "acknowledged": 0,
                "acknowledgement": 0,
                "address": "",
                "alarm": 1,
                "business_impact": 1,
                "check_attempt": 1,
                "check_command": "check_cpe",
                "check_interval": 86400,
                "check_period": "",
                "downtime": 0,
                "downtime_depth": 0,
                "downtimed": 0,
                "enable_active_checks": 1,
                "enable_passive_checks": 1,
                "flap_detection_enabled": 0,
                "handled": 0,
                "has_been_checked": 1,
                "host_name": "cpe40250",
                "is_flapping": 0,
                "last_check": "2025-08-08T06:01:38.842000-05:00",
                "last_hard_state": 0,
                "last_hard_state_change": "2025-08-08T06:01:38-05:00",
                "last_state_change": "2025-08-08T06:01:38-05:00",
                "latency": 842,
                "long_output": null,
                "max_check_attempts": 1,
                "next_check": "2025-08-09T06:01:38.842000-05:00",
                "output": "alarm/losi/offline OLT02:0/3/9-15 0.0.0.0",
                "perfdata": [
                    {
                        "critical": null,
                        "max": null,
                        "min": null,
                        "name": "dnbw",
                        "uom": "",
                        "value": 0.0,
                        "warning": null
                    },
                    {
                        "critical": null,
                        "max": null,
                        "min": null,
                        "name": "upbw",
                        "uom": "",
                        "value": 0.0,
                        "warning": null
                    }
                ],
                "problem": 1,
                "retry_interval": 60,
                "service_name": "",
                "severity": 2112,
                "state": 1,
                "state_long": "down",
                "state_type": 1,
                "vars": {
                    "administrative_info": {
                        "access": true,
                        "actions": [
                            "diagnostic",
                            "factory",
                            "reboot",
                            "reconfig",
                            "reprovision",
                            "unprovision"
                        ],
                        "active": true,
                        "address": "",
                        "address_profile": "nat",
                        "customer_address": "",
                        "customer_external_id": "",
                        "customer_name": "",
                        "external_voip": false,
                        "id": 40250,
                        "latitude": 10.927271,
                        "line_profile": "residential",
                        "longitude": -74.814567,
                        "model": "HG6144F",
                        "potses": [],
                        "profile_downstream": "400M",
                        "profile_name": "400 MB",
                        "profile_upstream": "400M",
                        "realm": "cpe",
                        "services": [
                            "dhcp",
                            "provision",
                            "tr069",
                            "txrx"
                        ],
                        "sn": "464854549ca50778",
                        "tech": "gpon",
                        "tr069": true,
                        "vendor": "FiberHome"
                    },
                    "business_impact": 1,
                    "cpe_registration_host": "OLT02",
                    "cpe_registration_id": "0/3/9-15",
                    "cpe_registration_state": "alarm",
                    "cpe_registration_tags": "OLT02-0/3/9",
                    "model": "HG6144F",
                    "search": "",
                    "type": "cpe",
                    "vendor": "FiberHome"
                }
            },
            "joins": {},
            "meta": {},
            "name": "cpe40250",
            "type": "Host"
        }
    ]
}
```

### Get the registration ID directly (PON with ONT number)

```bash
http --stream -a usuario:contraseña krill.phicus.es:4780/api/v2/monitoring/search type==Host regstate==alarm regtag==CAR-OLT02-0/3/9 | jq '.results[] | {regid: .attrs.vars.cpe_registration_id}'
{
  "regid": "0/3/9-15"
}
``` 

### Other monitoring query examples

```bash
http --stream -a usuario:contraseña krill.phicus.es:4780/api/v2/monitoring/search type==Host reghost==SMR-OLT03 limit==1
http --stream -a usuario:contraseña krill.phicus.es:4780/api/v2/monitoring/search type==Host reghost==SMR-OLT03 limit==1

{
    "count": 1732,
    "next": "http://krill.phicus.es:4780/api/v2/monitoring/search?limit=1&offset=1&reghost=SMR-OLT03&type=Host",
    "previous": null,
    "results": [
        {
            "attrs": {
                "acknowledged": 0,
                "acknowledgement": 0,
                "address": "",
                "alarm": 0,
                "business_impact": 1,
                "check_attempt": 1,
                "check_command": "check_cpe",
                "check_interval": 86400,
                "check_period": "",
                "downtime": 0,
                "downtime_depth": 0,
                "downtimed": 0,
                "enable_active_checks": 1,
                "enable_passive_checks": 1,
                "flap_detection_enabled": 0,
                "handled": 0,
                "has_been_checked": 1,
                "host_name": "cpe18838",
                "is_flapping": 0,
                "last_check": "2025-08-08T09:23:21.265000-05:00",
                "last_hard_state": 1,
                "last_hard_state_change": "2025-08-01T18:13:20-05:00",
                "last_state_change": "2025-08-01T18:13:20-05:00",
                "latency": 265,
                "long_output": null,
                "max_check_attempts": 1,
                "next_check": "2025-08-09T09:23:21.265000-05:00",
                "output": "online OLT03:0/14/3-7 0.0.0.0",
                "perfdata": [
                    {
                        "critical": null,
                        "max": null,
                        "min": null,
                        "name": "dnbw",
                        "uom": "",
                        "value": 923862.3,
                        "warning": null
                    },
                    {
                        "critical": null,
                        "max": null,
                        "min": null,
                        "name": "upbw",
                        "uom": "",
                        "value": 32692.7,
                        "warning": null
                    }
                ],
                "problem": 0,
                "retry_interval": 60,
                "service_name": "",
                "severity": 0,
                "state": 0,
                "state_long": "up",
                "state_type": 1,
                "vars": {
                    "administrative_info": {
                        "access": true,
                        "actions": [
                            "diagnostic",
                            "factory",
                            "reboot",
                            "reconfig",
                            "reprovision",
                            "unprovision"
                        ],
                        "active": true,
                        "address": "",
                        "address_profile": "nat",
                        "customer_address": "",
                        "customer_external_id": "",
                        "customer_name": "",
                        "external_voip": false,
                        "id": 18838,
                        "latitude": 11.249669,
                        "line_profile": "residential",
                        "longitude": -74.172168,
                        "model": "HG6143D",
                        "potses": [],
                        "profile_downstream": "400M",
                        "profile_name": "400 MB",
                        "profile_upstream": "400M",
                        "realm": "cpe",
                        "services": [
                            "dhcp",
                            "provision",
                            "tr069",
                            "txrx"
                        ],
                        "sn": "",
                        "tech": "gpon",
                        "tr069": true,
                        "vendor": "FiberHome"
                    },
                    "business_impact": 1,
                    "cpe_registration_host": "OLT03",
                    "cpe_registration_id": "0/14/3-7",
                    "cpe_registration_state": "online",
                    "cpe_registration_tags": "OLT03-0/14/3",
                    "model": "HG6143D",
                    "search": "",
                    "type": "cpe",
                    "vendor": "FiberHome"
                }
            },
            "joins": {},
            "meta": {},
            "name": "cpe",
            "type": "Host"
        }
    ]
}
```
### Filter to extract CPE and serial number

```bash
http --stream -a usuario:contraseña krill.phicus.es:4780/api/v2/monitoring/search type==Host reghost==SMR-OLT03 limit==1 | jq '.results[] | {name: .name, sn: .attrs.vars.administrative_info.sn}'
{
  "name": "cpe18838",
  "sn": "4648545497b054c0"
}
```
