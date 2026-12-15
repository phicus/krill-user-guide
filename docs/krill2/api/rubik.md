---
title: Rubik API v2
description: Rubik REST API v2 Overview.
lang: en-US
sidebar: auto
sidebarDepth: 2
prev: null
next: null
tags:
- krill2
- api
- rubik
---

# Rubik REST API v2 Overview

## Introduction

The Rubik [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) API lets you control Rubik resources
and objects through HTTP requests.

You can find the technical definitions in [Swagger](https://apikrill.phicus.es/swagger/v2/).

::: tip Points of interest:

- The prefix for all URLs is **`/api/v2/rubik`**.
- Most data retrieval resources are paginated.
- You must connect over HTTPS instead of HTTP.
- If required, access is now also possible via [OAuth](https://oauth.net/). If you are interested, contact the
  Phicus team.
  :::

## Endpoints


### Coverage check

The coverage check is, in turn, split into several phases:

1. [Search for the customer's address down to the street number or address type (square, avenue, etc.).](#address-search)
2. [Search for the customer's dwelling, specifying entrance, floor, door, etc.](#dwelling-search)
3. [If the **owner** providing the service needs the type of product to be processed to be specified, we request the available ones.](#product-search)
4. [We verify that there is coverage for the specified address, dwelling and product.](#coverage-verification)

##### Address search

To search for a customer's possible addresses, send a GET request to the endpoint **`/api/v2/rubik/addresses/`**, passing some of the following available *query params* to narrow down the results:

* **`city`**: City
* **`country`**: Country
* **`locality`**: Locality or neighbourhood
* **`postCode`**: Postal code
* **`stateOrProvince`**: State or province
* **`streetType`**: Type of public road: Street, Avenue, Square, etc.
* **`streetName`**: Name of the street or other type of road
* **`streetNr`**: Number identifying the property on the public road. Can be combined with streetNrLast for range addresses
* **`streetSuffix`**: A modifier denoting a relative address
* **`streetNrLast`**: Last number in a range of street numbers assigned to a property
* **`streetNrLastSuffix`**: Suffix of the last street number for a range address

The response will be a JSON of the type:

```json
{
    "addresses": [ 
        // List of addresses matching the search
    ],
    "_meta": {
        "clues": { // Suggestions for the different query params 
            "postcode": [], 
            "locality": [],
            "city": [],
            "stateOrProvince": [],
            "streetType": [],
            "streetName": [],
            "streetNr": []
        },
        "errors": [] // Possible errors detected in the address search
    }
}
```

::: details Usage example
Request URL (Method: **GET**): **`/api/v2/rubik/addresses/?postCode=17200&streetName=Abat%20Escarre&streetType=CALLE&streetNr=2`**

Response:

```json
{
    "addresses": [
        {
            "id": "17000831539000002       ",
            "streetNr": 2,
            "streetNrSuffix": "",
            "streetNrLast": "",
            "streetNrLastSuffix": "",
            "streetName": "Abat Escarre",
            "streetType": "CALLE",
            "streetSuffix": "",
            "postCode": "17200",
            "locality": "Palafrugell",
            "city": "PALAFRUGELL",
            "stateOrProvince": "GIRONA",
            "country": "spain",
            "geographicLocation": "Nº 2",
            "type": "finca",
            "source": "neba",
            "uid": "17000831539000002       "
        }
    ],
    "_meta": {
        "clues": {
            "postcode": [],
            "locality": [],
            "city": [],
            "stateOrProvince": [
                "MURCIA",
                "PALENCIA",
                "VALLADOLID",
                "LEON",
                "ZAMORA",
                "BURGOS",
                "Barcelona",
                "A CORUÑA",
                "ARABA/ALAVA",
                "ALBACETE",
                "ALICANTE",
                "ALMERIA",
                "ASTURIAS",
                "AVILA",
                "BADAJOZ",
                "BALEARES",
                "BIZKAIA",
                "CACERES",
                "CADIZ",
                "CANTABRIA",
                "CASTELLON",
                "CEUTA",
                "CIUDAD REAL",
                "CORDOBA",
                "CUENCA",
                "GIPUZKOA",
                "GIRONA",
                "GRANADA",
                "GUADALAJARA",
                "HUELVA",
                "HUESCA",
                "JAEN",
                "LA RIOJA",
                "LAS PALMAS",
                "LUGO",
                "LLEIDA",
                "MADRID",
                "MALAGA",
                "MELILLA",
                "NAVARRA",
                "OURENSE",
                "PONTEVEDRA",
                "SALAMANCA",
                "SANTA CRUZ DE TENERIFE",
                "SEGOVIA",
                "SEVILLA",
                "SORIA",
                "TARRAGONA",
                "TERUEL",
                "TOLEDO",
                "VALENCIA",
                "ZARAGOZA"
            ],
            "streetType": [
                "CALLE"
            ],
            "streetName": [
                "Abat Escarre"
            ],
            "streetNr": []
        },
        "errors": []
    }
}
```
:::

##### Dwelling search

Once the customer's address is identified, we need to look up the dwelling itself. To do so, send a POST request to the endpoint **`/api/v2/rubik/subaddresses/`**, passing as the **body** or **payload** the **address** JSON object obtained from the previous query.

We will get a list of dwellings, with the following schema:
```json
{
      "owner": "neba", // Owner or service provider that can provide coverage at this dwelling
      "geographicSubAddress": {
            // Dwelling detail
      },
      "uids": [
            // List of dwelling identifiers
      ]
}
```

The possible attributes of the dwelling detail are:

* **`buildingName`**: Name of the building, if it has a known one.
* **`buildingNameSuffix`**: Building name suffix.
* **`levelNumber`**: Level number, for example: 1, for the 1st floor.
* **`subUnitNumber`**: Sub-unit discriminator, often just a simple number, for example FLAT 5.
* **`subUnitType`**: Sub-unit type, such as: flat, dock, suite, shop, tower, etc.
* **`stairCase`**: Staircase, which can be a number or a letter.
* **`door`**: Number or letter indicating the door.
* **`doorType`**: Door type, for example: Left, Right, etc.


UIDs are the different unique identifiers of an address and dwelling. They can be given in different formats (Gescal, Aravato, or any other internal identifier of the **owner**). Therefore, the possible UIDs of a dwelling are returned as JSON of the type:

```json
{
  "externalId": "17000830104400007         002",
  "refId": "gescal"
}
```

This specifies the **`externalId`**, which is the dwelling identifier itself, and the **`refId`**, which specifies the format of that **id**.

::: tip Additional note on UIDs
The UID list may also come with a **`product`** attribute or a **`_meta`** attribute, depending on the **owner**'s own specifications.
:::

::: details Usage example
Request URL (Method: **POST**): **`/api/v2/rubik/subaddresses`**

Request payload:
```json
{
    "id": "17000831539000002       ",
    "streetNr": 2,
    "streetNrSuffix": "",
    "streetNrLast": "",
    "streetNrLastSuffix": "",
    "streetName": "Abat Escarre",
    "streetType": "CALLE",
    "streetSuffix": "",
    "postCode": "17200",
    "locality": "Palafrugell",
    "city": "PALAFRUGELL",
    "stateOrProvince": "GIRONA",
    "country": "spain",
    "geographicLocation": "Nº 2",
    "type": "finca",
    "source": "neba",
    "uid": "17000831539000002       "
}
```

Response:

```json
[
    {
        "owner": "neba",
        "geographicSubAddress": {
            "subUnitType": "",
            "subUnitNumber": "",
            "buildingName": "",
            "buildingNameSuffix": "",
            "stairCase": null,
            "levelNumber": "BA",
            "doorType": null,
            "door": null
        },
        "uids": [
            {
                "externalId": "17000831539000002         BA",
                "refId": "gescal"
            }
        ]
    },
    {
        "owner": "neba",
        "geographicSubAddress": {
            "subUnitType": "",
            "subUnitNumber": "",
            "buildingName": "",
            "buildingNameSuffix": "",
            "stairCase": null,
            "levelNumber": "CH",
            "doorType": null,
            "door": null
        },
        "uids": [
            {
                "externalId": "17000831539000002         CH",
                "refId": "gescal"
            }
        ]
    }
]
```
:::

##### Product search

If the **owner** specifies so in its configuration, it may require a **product** type to be attached to the UID whose coverage is to be checked. To do so, send a POST request to the endpoint **`/api/v2/rubik/products`**, including in the request **payload** or **body** the **subaddress** obtained in the previous query for which you want to obtain the products.

The response to this endpoint will be a JSON with the following attributes:

```json
{
    "owner": "neba",
    "uids": [
        {
            "externalId": "17000831539000002         BA",
            "refId": "gescal",
            "product": "ftth-local",
            "_meta": {
                "lagl": "17660007032755",
                "overload": false,
                "extension_datetime": null,
                "extension_description": null
            }
        }
    ]
}
```

This JSON, with a structure similar to the response of the [dwelling search](#dwelling-search), contains a list of associated **products** within the UIDs, with the possibility of adding additional information within the **`_meta`** attribute.

::: tip Note for the **owner** NEBA
If the returned product contains the value *sin-cobertura*, the dwelling directly has no current possibility of processing service registrations, with no need to check coverage.

Example response:
```json
{
    "owner": "neba",
    "uids": [
        {
            "externalId": "17000830104400007         002",
            "refId": "gescal",
            "product": "sin-cobertura",
            "_meta": {
                "overload": false,
                "extension_datetime": null,
                "extension_description": null
            }
        }
    ]
}
```
:::

::: details Usage example
Request URL (Method: **POST**): **`/api/v2/rubik/products`**

Request payload:
```json
{
    "owner": "neba",
    "geographicSubAddress": {
        "subUnitType": "",
        "subUnitNumber": "",
        "buildingName": "",
        "buildingNameSuffix": "",
        "stairCase": null,
        "levelNumber": "BA",
        "doorType": null,
        "door": null
    },
    "uids": [
        {
            "externalId": "17000831539000002         BA",
            "refId": "gescal"
        }
    ]
}
```

Response:

```json
{
    "owner": "neba",
    "uids": [
        {
            "externalId": "17000831539000002         BA",
            "refId": "gescal",
            "product": "ftth-local",
            "_meta": {
                "lagl": "17660007032755",
                "overload": false,
                "extension_datetime": null,
                "extension_description": null
            }
        },
        {
            "externalId": "17000831539000002         BA",
            "refId": "gescal",
            "product": "ftth-residencial",
            "_meta": {
                "ppapie": "17100007062061",
                "overload": false,
                "extension_datetime": null,
                "extension_description": null
            }
        },
        {
            "externalId": "17000831539000002         BA",
            "refId": "gescal",
            "product": "ftth-empresa",
            "_meta": {
                "ppapie": "17100007062061",
                "overload": false,
                "extension_datetime": null,
                "extension_description": null
            }
        }
    ]
}
```
:::

##### Coverage verification

After obtaining the **UID** (unique dwelling identifier) and the **product** (if required by the **owner**), you must check whether there is coverage for it.

Coverage verification is done by sending a POST request to the endpoint **`/api/v2/rubik/verify/`**, specifying the **owner** and the **UID** to be checked:

```json
{
    "owner": "neba",
    "uids": [
        {
            "externalId": "17000831539000002         BA",
            "refId": "gescal",
            "product": "ftth-local",
            "_meta": {
                "lagl": "17660007032755",
                "overload": false,
                "extension_datetime": null,
                "extension_description": null
            }
        }
    ]
}
```

The response to this request will be a JSON with the following attributes:

* **`code`**: 100 for coverage, 302 for no coverage.
* **`message`**: Coverage confirmation or rejection message.
* **`description`**: Detail of the response obtained by the **owner** to the coverage verification.
* **`_meta`**: Additional data provided by the **owner**.

::: details Usage example
Request URL (Method: **POST**): **`/api/v2/rubik/products`**

Request payload:
```json
{
    "owner": "neba",
    "uids": [
        {
            "externalId": "17000831539000002         BA",
            "refId": "gescal",
            "product": "ftth-local",
            "_meta": {
                "lagl": "17660007032755",
                "overload": false,
                "extension_datetime": null,
                "extension_description": null
            }
        }
    ]
}
```

Response:
```json
{
    "code": 100,
    "message": "address verified successfully",
    "description": "LRE C=1766008 P=17100007062061 L=17660007032755",
    "_meta": [
        {    
            "IN-PAI-L": "1766008001",
            "CO-PRD-PAI-L": null
        },
        {   
            "IN-PAI-L": null,
            "CO-PRD-PAI-L": null
        }
    ]
}
```
:::

### Services query

Request URL (Method: **GET**): **`/api/v2/rubik/services`**

At this endpoint you can list, create, modify and delete services regardless of the **owner** they
belong to.

#### Result pagination

Results are paginated by default with a maximum of 10 items per page. These values can be
changed through the **query parameters**:

* **`limit`**: Number of items per page
* **`offset`**: Item number from which results are returned

We will get a JSON with the following attributes:

* **`count`**: Total number of items
* **`next`**: Next page of results
* **`previous`**: Previous page of results
* **`results`**: Results limited to the specified number of items per page

::: details Usage example
Request URL (Method: **GET**): **`/api/v2/rubik/services/?limit=5&offset=5`**:

Response:

```json
{
    "count": 3319,
    "next": "/api/v2/rubik/services/?limit=5&offset=10",
    "previous": "/api/v2/rubik/services/?limit=5",
    "results": [
        {
            "id": 28,
            "owner": "acme",
            "address_uid": "UF030005500000000000000000000000139985",
            "remote_id": "485754433c23191a",
            "state": "canceled",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "100M_100M_RES_XPU-DHCP_NTV",
            "ppai": "_BLANK_",
            "tv_remote_id": null,
            "crm_phone_label": "968676545",
            "crm_contact_label": "K",
            "crm_external_id": "AKI002",
            "crm_customer_label": "AkiWifi",
            "administrative_id": "UES505AAA0928",
            "order_id": null,
            "reason": "",
            "planned": null,
            "created": "2021-02-04T12:43:12.509240+01:00",
            "updated": "2021-02-05T11:27:00.641732+01:00"
        },
        {
            "id": 29,
            "owner": "acme",
            "address_uid": "UF030005500000000000000000000000139985",
            "remote_id": "HWTC3C23191A",
            "state": "canceled",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "100M_100M_RES_XPU-DHCP_NTV",
            "ppai": "_BLANK_",
            "tv_remote_id": "",
            "crm_phone_label": "600000000",
            "crm_contact_label": "",
            "crm_external_id": "12345678A",
            "crm_customer_label": "Cliente",
            "administrative_id": "UES505AAA0930",
            "order_id": null,
            "reason": "",
            "planned": null,
            "created": "2021-02-05T11:22:49.608455+01:00",
            "updated": "2021-02-05T11:22:49.608023+01:00"
        },
        {
            "id": 30,
            "owner": "acme",
            "address_uid": "UL030006700000000000000000000000000173",
            "remote_id": "HWTC3C23191B",
            "state": "canceled",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "300M_300M_RES_XPU-DHCP_NTV",
            "ppai": "_BLANK_",
            "tv_remote_id": "",
            "crm_phone_label": "600000000",
            "crm_contact_label": "",
            "crm_external_id": "12345678A",
            "crm_customer_label": "Cliente",
            "administrative_id": "UES505AAA0932",
            "order_id": null,
            "reason": "",
            "planned": null,
            "created": "2021-02-05T11:35:12.664779+01:00",
            "updated": "2021-02-05T11:35:12.664377+01:00"
        },
        {
            "id": 32,
            "owner": "acme",
            "address_uid": "UF030005500000000000000000000000139985",
            "remote_id": "485754433c23191a",
            "state": "down",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "300M_300M_RES_XPU-DHCP_NTV",
            "ppai": "_BLANK_",
            "tv_remote_id": "",
            "crm_phone_label": "987887766",
            "crm_contact_label": "",
            "crm_external_id": "T",
            "crm_customer_label": "Tesdt",
            "administrative_id": "UES505AAA0934",
            "order_id": null,
            "reason": "",
            "planned": null,
            "created": "2021-02-05T11:47:43.225911+01:00",
            "updated": "2021-02-05T11:54:42.937291+01:00"
        },
        {
            "id": 33,
            "owner": "acme",
            "address_uid": "INVENT",
            "remote_id": "485754433c23191a",
            "state": "canceled",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "100M_100M_RES_XPU-DHCP_NTV",
            "ppai": "_BLANK_",
            "tv_remote_id": "",
            "crm_phone_label": "745678999",
            "crm_contact_label": "",
            "crm_external_id": "56789o",
            "crm_customer_label": "546789",
            "administrative_id": "UES505AAA0935",
            "order_id": null,
            "reason": "",
            "planned": null,
            "created": "2021-02-12T10:15:21.894200+01:00",
            "updated": "2021-02-12T10:15:21.893763+01:00"
        }
    ]
}
```

:::

#### Result sorting

We use the **query parameter** **`sort`** to sort the results, indicating the attribute we want to sort by.
queremos ordenar.

::: tip Descending order
To reverse the order, add a **`-`** character before the attribute,
for example: **`/api/v2/rubik/services/?sort=-owner`**.
:::

::: details Usage example
Request URL (Method: **GET**): **`/api/v2/rubik/services/?sort=-owner`**

Response:

```json
{
    "count": 3319,
    "next": "/api/v2/rubik/services/?limit=5&offset=10&sort=-owner",
    "previous": "/api/v2/rubik/services/?limit=5&sort=-owner",
    "results": [
        {
            "id": 746,
            "owner": "telesilvestre",
            "address_uid": "",
            "remote_id": null,
            "state": "ordered",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "100M_100M_RES_XPU-DHCP_NTV",
            "ppai": "NO_APLICA",
            "tv_remote_id": "",
            "crm_phone_label": "666777888",
            "crm_contact_label": "test",
            "crm_external_id": "1",
            "crm_customer_label": "test",
            "administrative_id": "0123456789100123456789100123456789100",
            "order_id": null,
            "reason": "",
            "planned": null,
            "created": "2023-02-24T09:40:57.640054+01:00",
            "updated": "2023-02-24T09:40:57.639172+01:00"
        },
        {
            "id": 760,
            "owner": "telesilvestre",
            "address_uid": "",
            "remote_id": null,
            "state": "ordered",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "100M_100M_RES_XPU-DHCP_NTV",
            "ppai": "NO_APLICA",
            "tv_remote_id": "",
            "crm_phone_label": "622118192",
            "crm_contact_label": "",
            "crm_external_id": "00",
            "crm_customer_label": "X",
            "administrative_id": "0123456789100123456789100123456789100",
            "order_id": null,
            "reason": "",
            "planned": null,
            "created": "2023-02-24T10:10:53.151532+01:00",
            "updated": "2023-02-24T10:10:53.150905+01:00"
        },
        {
            "id": 761,
            "owner": "telesilvestre",
            "address_uid": "",
            "remote_id": null,
            "state": "ordered",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "100M_100M_RES_XPU-DHCP_NTV",
            "ppai": "NO_APLICA",
            "tv_remote_id": "",
            "crm_phone_label": "622118192",
            "crm_contact_label": "",
            "crm_external_id": "00",
            "crm_customer_label": "X",
            "administrative_id": "0123456789100123456789100123456789100",
            "order_id": null,
            "reason": "",
            "planned": null,
            "created": "2023-02-24T10:10:59.895176+01:00",
            "updated": "2023-02-24T10:10:59.894573+01:00"
        },
        {
            "id": 747,
            "owner": "telesilvestre",
            "address_uid": "",
            "remote_id": null,
            "state": "ordered",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "100M_100M_RES_XPU-DHCP_NTV",
            "ppai": "NO_APLICA",
            "tv_remote_id": "",
            "crm_phone_label": "666777888",
            "crm_contact_label": "test",
            "crm_external_id": "1",
            "crm_customer_label": "test",
            "administrative_id": "0123456789100123456789100123456789100",
            "order_id": null,
            "reason": "",
            "planned": null,
            "created": "2023-02-24T09:41:44.110836+01:00",
            "updated": "2023-02-24T09:41:44.110260+01:00"
        },
        {
            "id": 754,
            "owner": "telesilvestre",
            "address_uid": "",
            "remote_id": null,
            "state": "ordered",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "100M_100M_RES_XPU-DHCP_NTV",
            "ppai": "NO_APLICA",
            "tv_remote_id": "",
            "crm_phone_label": "636363636",
            "crm_contact_label": "",
            "crm_external_id": "4",
            "crm_customer_label": "Vladimir",
            "administrative_id": "0123456789100123456789100123456789100",
            "order_id": null,
            "reason": "",
            "planned": null,
            "created": "2023-02-24T09:58:35.382094+01:00",
            "updated": "2023-02-24T09:58:35.381385+01:00"
        }
    ]
}
```
:::

#### Result filtering

The services list can be filtered by the following attributes:

* **`search`**: text search within most of the attributes of the service object.
* **`owner`**: filter by the name of the service **owner**.
* **`state`**: filter by the service state (**state**).

::: details Usage example
Request URL (Method: **GET**): **`/api/v2/rubik/services/?owner=telesilvestre&state=canceled&limit=5&offset=0`**

Response:

```json
{
    "count": 7,
    "next": "/api/v2/rubik/services/?limit=5&offset=5&owner=telesilvestre&state=canceled",
    "previous": null,
    "results": [
        {
            "id": 35,
            "owner": "telesilvestre",
            "address_uid": "P0000098384",
            "remote_id": "XTA0023",
            "state": "canceled",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "17",
            "ppai": "NO_APLICA",
            "tv_remote_id": "",
            "crm_phone_label": "968431511",
            "crm_contact_label": "Just a test",
            "crm_external_id": "XTA0023",
            "crm_customer_label": "TEST Rubik",
            "administrative_id": "51200000006",
            "order_id": null,
            "reason": "Testing",
            "planned": "2021-03-26 12:00",
            "created": "2021-03-02T10:54:19.444783+01:00",
            "updated": "2021-04-22T13:20:03.305030+02:00"
        },
        {
            "id": 37,
            "owner": "telesilvestre",
            "address_uid": "P0003821561",
            "remote_id": "T0003",
            "state": "canceled",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "17",
            "ppai": "NO_APLICA",
            "tv_remote_id": "",
            "crm_phone_label": "968431511",
            "crm_contact_label": "Testing",
            "crm_external_id": "T0003",
            "crm_customer_label": "TEST Rubik",
            "administrative_id": "51200000008",
            "order_id": null,
            "reason": "Test",
            "planned": "2021-04-26 12:00",
            "created": "2021-03-25T13:53:43.681476+01:00",
            "updated": "2021-04-26T14:50:03.713728+02:00"
        },
        {
            "id": 48,
            "owner": "telesilvestre",
            "address_uid": "P0000098703",
            "remote_id": "T00005",
            "state": "canceled",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "58",
            "ppai": "NO_APLICA",
            "tv_remote_id": "",
            "crm_phone_label": "968431512",
            "crm_contact_label": "Testing",
            "crm_external_id": "T00005",
            "crm_customer_label": "Test Phicus",
            "administrative_id": "51200000009",
            "order_id": null,
            "reason": "Tsting",
            "planned": "2021-04-30 12:00",
            "created": "2021-04-26T08:08:55.178301+02:00",
            "updated": "2021-04-26T08:28:17.815260+02:00"
        },
        {
            "id": 49,
            "owner": "telesilvestre",
            "address_uid": "P0002261135",
            "remote_id": "T000006",
            "state": "canceled",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "58",
            "ppai": "NO_APLICA",
            "tv_remote_id": "",
            "crm_phone_label": "968431513",
            "crm_contact_label": "Test",
            "crm_external_id": "T000006",
            "crm_customer_label": "Test Phicus",
            "administrative_id": "51200000010",
            "order_id": null,
            "reason": "",
            "planned": "2021-06-21 23:00",
            "created": "2021-04-26T08:34:00.966789+02:00",
            "updated": "2021-07-16T12:55:03.348000+02:00"
        },
        {
            "id": 56,
            "owner": "telesilvestre",
            "address_uid": "TELESILVESTRE_INVENT",
            "remote_id": "T00045",
            "state": "canceled",
            "last_state": "initialized",
            "installation_info": {},
            "service_profile": "300M_300M_RES_XPU-DHCP_NTV",
            "ppai": "NO_APLICA",
            "tv_remote_id": "",
            "crm_phone_label": "968431511",
            "crm_contact_label": "",
            "crm_external_id": "T00045",
            "crm_customer_label": "Pavel",
            "administrative_id": "TELESILVESTRE_INVENT",
            "order_id": null,
            "reason": "",
            "planned": null,
            "created": "2021-06-11T11:30:59.177384+02:00",
            "updated": "2021-06-11T11:31:21.314906+02:00"
        }
    ]
}
```
:::

#### Single service query

You can also query the status of a single service.

::: details Usage example
Request URL (Method: **GET**): **`/api/v2/rubik/services/{id}/`**

Response:

```json
{
    "id": 35,
    "owner": "telesilvestre",
    "address_uid": "P0000098384",
    "remote_id": "XTA0023",
    "state": "canceled",
    "last_state": "initialized",
    "installation_info": {},
    "service_profile": "17",
    "ppai": "NO_APLICA",
    "tv_remote_id": "",
    "crm_phone_label": "968431511",
    "crm_contact_label": "Just a test",
    "crm_external_id": "XTA0023",
    "crm_customer_label": "TEST Rubik",
    "administrative_id": "51200000006",
    "order_id": null,
    "reason": "Testing",
    "planned": "2021-03-26 12:00",
    "created": "2021-03-02T10:54:19.444783+01:00",
    "updated": "2021-04-22T13:20:03.305030+02:00"
}
```
:::

### Service creation

To create a service, Rubik performs the following prior steps:

1. [Retrieving the configuration of the **owners** we have enabled.](#retrieving-owner-settings)
2. [Coverage check](#coverage-check)
3. [Registering the service.](#creating-the-service)

#### Retrieving **owner** settings

Each **owner**, or **service owner**, has a specific configuration that distinguishes it from the others and enables or disables certain features when creating and modifying services.

To obtain the settings of the different **owners**, make the following request: **`/api/v2/rubik/owner-settings/`**.

We will get a JSON specifying the settings of each **owner**:

```json
{
    "onwer_1": {
        "diagnostic_actions": {
            "TST_FTTH_RESET_ONT": "ONT reset"
        },
        "diagnostic_tests": {
            "TST_FTTH_CONF_EMP": "Configuration Test",
            "TST_FTTH_OSTATE": "Check Optical Status",
            "TST_FTTH_ONT_OLT": "Verificación de Configuración ONT en OLT"
        },
        "has_otb_change": false,
        "has_products_api": true,
        "has_tickets": false,
        "ppais": [
            {
                "id": "300000000001",
                "label": "Murcia/local",
            },
            {
                "id": "300000000000",
                "label": "Murcia",
            }
        ],
        "reserve_expiration": 168,
        "service_profiles": [
            {
                "id": "9",
                "label": "600 Mbps",
                "_meta": {
                    "products": [
                        "ftth-residential",
                        "ftth-business",
                    ]
                }
            },
            {
                "id": "11",
                "label": "1 Gbps",
                "_meta":{
                    "products": [
                        "ftth-local",
                    ]
                }
            },
        ]


    },
    "owner_2": {
        // Owner 2 settings...
    }
}
```

The attributes that configure each owner are the following:

* **`diagnostic_actions`**: Possible actions on the ONT. For example: Reset.
* **`diagnostic_tests`**: Possible diagnostic tests. For example: "Check optical status".
* **`has_otb_change`**: Allows changing the CTO after the service is registered.
* **`has_products_api`**: The service requires obtaining the available products for the coverage search once an address is specified.
* **`has_tickets`**: The service can create **support tickets**.
* **`ppais`**: List of PPAIs/Links/LAGL available for the service.
* **`reserve_expiration`**: Maximum time (in hours) before the service reservation expires and is automatically cancelled if its state has not been changed to **ordered**.
* **`service_profiles`**: List of speed profiles available for the service.


#### Creating the service

Once a dwelling has been confirmed to have coverage, you can proceed to process the service registration on it.

A service is registered by sending a POST request to the endpoint **`/api/v2/rubik/services/`**, specifying the address, dwelling and UID data, as well as other values required to process the registration.

You can check the Rubik API schema (**Open Schema 3.0**) at the following link:
[Rubik Schema](https://prekrill.phicus.es/static/schemas/rubik.json) 

Attributes for service registration:

* **`owner`**: Name of the **owner**, or service owner, on which the registration will be processed.
* **`service_profile`**: Service profile (the available values are obtained from the [*owner* settings](#retrieving-owner-settings)).
* **`crm_external_id`**: External ID used to identify the end customer. It can be the national ID, CRM ID, etc.
* **`crm_customer_label`**: Name of the end customer.
* **`crm_phone_label`**: Contact number of the end customer.
* **`crm_contact_label`**: Additional comments from the end customer. For example, time availability, or ONT installation location, etc.
* **`remote_id`**: Remote ID of the ONU according to the **owner**'s specifications.
* **`ppai`**: Interconnection point, if required by the **owner** (the available values are obtained from the [*owner* settings](#retrieving-owner-settings)).
* **`uids`**: List of UIDs on which the installation will be done. If the owner requires *product* to be specified, this value must be specified in the corresponding UID.
* **`address`**: **address** object selected from the [address search](#address-search), containing the **geographicSubAddress** selected in the [dwelling search](#dwelling-search)
* **`address_uid`**: Unique dwelling identifier based on the **owner**.
* **`extrainfo`**: Additional information required specifically by each **owner**. You can check the attributes required by each **owner** in the **RubikFTTHServiceCreate** section of the Open API Schema ([Rubik Schema](https://prekrill.phicus.es/static/schemas/rubik.json))

::: details Usage example
Request URL (Method: **POST**): **`/api/v2/rubik/services`**

Request payload:
```json
{
    "owner": "neba",
    "service_profile": "F11",
    "tv_remote_id": "",
    "crm_external_id": "1",
    "crm_customer_label": "Prueba",
    "crm_phone_label": "600123456",
    "crm_contact_label": "Comentario",
    "uids": [
        {
            "externalId": "17000831539000002         BA",
            "refId": "gescal",
            "product": "ftth-local",
            "_meta": {
                "lagl": "17660007032755",
                "overload": false,
                "extension_datetime": null,
                "extension_description": null
            }
        }
    ],
    "remote_id": "1",
    "ppai": "NO_APLICA",
    "address": {
        "id": "17000831539000002       ",
        "streetNr": 2,
        "streetNrSuffix": "",
        "streetNrLast": "",
        "streetNrLastSuffix": "",
        "streetName": "Abat Escarre",
        "streetType": "CALLE",
        "streetSuffix": "",
        "postCode": "17200",
        "locality": "Palafrugell",
        "city": "PALAFRUGELL",
        "stateOrProvince": "GIRONA",
        "country": "spain",
        "geographicLocation": "Nº 2",
        "type": "finca",
        "source": "neba",
        "uid": "17000831539000002       ",
        "geographicSubAddress": [
            {
                "owner": "neba",
                "geographicSubAddress": {
                    "subUnitType": "",
                    "subUnitNumber": "",
                    "buildingName": "",
                    "buildingNameSuffix": "",
                    "stairCase": null,
                    "levelNumber": "BA",
                    "doorType": null,
                    "door": null
                },
                "uids": [
                    {
                        "externalId": "17000831539000002         BA",
                        "refId": "gescal",
                        "product": "ftth-local",
                        "_meta": {
                            "lagl": "17660007032755",
                            "overload": false,
                            "extension_datetime": null,
                            "extension_description": null
                        }
                    }
                ]
            }
        ]
    }
}
```

Response:
```json

```
:::

### NEBA usage examples

#### NEBA LOCAL service creation on vacant (without number portability)

When there is no previous Telefonica installation. PTRO installation is requested. There is no **IUA** (Unique Access Identifier) at the dwelling.

::: details Usage example
Request URL (Method: **POST**): **`/api/v2/rubik/services`**

Request payload:
```json
{
  "owner": "neba",
  "address_uid": "123456",
  "product": "ftth-local",
  "service_profile": "L9",
  "ppai": "17660007032755",
  "crm_external_id": "PAM-12345",
  "crm_phone_label": "723456789",
  "crm_customer_label": "Juan Perez Martinez",
  "extrainfo": {
    "DS-NOM-CDR-TEC": "Nombre coordinador tecnico",
    "DS-AP1-CDR-TEC": "Apellido coordinador tecnico",
    "NU-TLF-PPL-TEC-TX": "623456789",
    "DS-EMA-COO-TEC-PPL": "email@example.com",
    "NU-FAX-TX": "623456789",
    "NU-TLF-ALT-TEC-TX": "623456789",
    "DS-EMA-COO-TEC-ALV": "tech2@example.com",
    "NU-TLF-CTO-2-TX": "623456789",
    "DS-OBS-DOM": "Junto a cementerio",
    "IN-SER-MTO-PMM": "N",
    "CO-OPD-VLAN-FTTH": "1234",
    "IN-PORTABILIDAD": "N"
  }
}
```

Response:
```json
{
  "id": 3438,
  "address_uid": "123456",
  "administrative_id": null,
  "crm_contact_label": null,
  "crm_customer_label": "Juan Perez Martinez",
  "crm_external_id": "PAM-12345",
  "crm_phone_label": "723456789",
  "owner_state": "VAL",
  "owner": "neba",
  "ppai": "17660007032755",
  "product": "ftth-local",
  "remote_id": null,
  "service_profile": "L9",
  "state": "InProgress",
  "created": "2023-11-10T17:25:43.969635+01:00",
  "updated": "2023-11-10T17:25:44.034026+01:00",
  "planned": null,
  "reason": "",
  "order_id": "42:231110172544:",
  "last_state": null,
  "installation_info": {}
}
```
:::

#### NEBA LOCAL service creation on occupied (without number portability)

There is a previous PTRO installation and the **IUA** is known.

::: details Usage example
Request URL (Method: **POST**): **`/api/v2/rubik/services`**

Request payload:
```json
{
  "owner": "neba",
  "address_uid": "123456",
  "product": "ftth-local",
  "service_profile": "L9",
  "ppai": "17660007032755",
  "crm_external_id": "PAM-12345",
  "crm_phone_label": "723456789",
  "crm_customer_label": "Juan Perez Martinez",
  "extrainfo": {
    "NU-CMR-IUA": "123456789012",
    "DS-NOM-CDR-TEC": "Nombre coordinador tecnico",
    "DS-AP1-CDR-TEC": "Apellido coordinador tecnico",
    "NU-TLF-PPL-TEC-TX": "623456789",
    "DS-EMA-COO-TEC-PPL": "email@example.com",
    "NU-FAX-TX": "623456789",
    "NU-TLF-ALT-TEC-TX": "623456789",
    "DS-EMA-COO-TEC-ALV": "tech2@example.com",
    "NU-TLF-CTO-2-TX": "623456789",
    "DS-OBS-DOM": "Junto a iglesia",
    "IN-SER-MTO-PMM": "N",
    "CO-OPD-VLAN-FTTH": "1234",
    "IN-PORTABILIDAD": "N"
  }
}
```

Response:
```json
{
  "id": 3438,
  "address_uid": "123456",
  "administrative_id": null,
  "crm_contact_label": null,
  "crm_customer_label": "Juan Perez Martinez",
  "crm_external_id": "PAM-12345",
  "crm_phone_label": "723456789",
  "owner_state": "VAL",
  "owner": "neba",
  "ppai": "17660007032755",
  "product": "ftth-local",
  "remote_id": null,
  "service_profile": "L9",
  "state": "InProgress",
  "created": "2023-11-10T17:25:43.969635+01:00",
  "updated": "2023-11-10T17:25:44.034026+01:00",
  "planned": null,
  "reason": "",
  "order_id": "42:231110172544:",
  "last_state": null,
  "installation_info": {}
}
```
:::

#### NEBA service creation on vacant (without number portability)

There is no previous Telefonica installation. PTRO installation is requested. There is no **IUA** at the dwelling.

::: details Usage example
Request URL (Method: **POST**): **`/api/v2/rubik/services`**

Request payload:
```json
{
    "owner": "neba",
    "address_uid": "123456",
    "product": "ftth-residential",
    "service_profile": "F11",
    "ppai": "12220005001233",
    "crm_external_id": "PAM-12345",
    "crm_customer_label": "Nombre y apellidos de cliente",
    "crm_phone_label": "723456789",
    "extrainfo": {
        "DS-NOM-CDR-TEC": "Nombre coordinador tecnico",
        "DS-AP1-CDR-TEC": "Apellido coordinador tecnico",
        "NU-TLF-PPL-TEC-TX": "623456789",
        "DS-EMA-COO-TEC-PPL": "email@example.com",
        "NU-FAX-TX": "623456789",
        "NU-TLF-ALT-TEC-TX": "623456789",
        "DS-EMA-COO-TEC-ALV": "tech2@example.com",
        "NU-TLF-CTO-2-TX": "623456789",
        "DS-OBS-DOM": "Junto a cementerio",
        "IN-SER-MTO-PMM": "N",
        "CO-OPD-VLAN-FTTH": "1234",
        "IN-PORTABILIDAD": "N",
    }
}
```
Response:
```json
{
  "id": 3438,
  "address_uid": "123456",
  "administrative_id": null,
  "crm_contact_label": null,
  "crm_customer_label": "Juan Perez Martinez",
  "crm_external_id": "PAM-12345",
  "crm_phone_label": "723456789",
  "owner_state": "VAL",
  "owner": "neba",
  "ppai": "17660007032755",
  "product": "ftth-residential",
  "remote_id": null,
  "service_profile": "F11",
  "state": "InProgress",
  "created": "2023-11-10T17:25:43.969635+01:00",
  "updated": "2023-11-10T17:25:44.034026+01:00",
  "planned": null,
  "reason": "",
  "order_id": "42:231110172544:",
  "last_state": null,
  "installation_info": {}
}
```
:::

#### NEBA service creation on occupied (without number portability)

There is a previous PTRO installation and the **IUA** is known.

::: details Usage example
Request URL (Method: **POST**): **`/api/v2/rubik/services`**

Request payload:
```json
{
    "owner": "neba",
    "address_uid": "123456",
    "product": "ftth-residential",
    "service_profile": "F11",
    "ppai": "12220005001233",
    "crm_external_id": "PAM-12345",
    "crm_customer_label": "Nombre y apellidos de cliente",
    "crm_phone_label": "723456789",
    "extrainfo": {
        "NU-CMR-IUA": "723456789012",
        "DS-NOM-CDR-TEC": "Nombre coordinador tecnico",
        "DS-AP1-CDR-TEC": "Apellido coordinador tecnico",
        "NU-TLF-PPL-TEC-TX": "7234567890",
        "DS-EMA-COO-TEC-PPL": "email@example.com",
        "NU-FAX-TX": "723456789",
        "NU-TLF-ALT-TEC-TX": "723456789",
        "DS-EMA-COO-TEC-ALV": "tech2@example.com",
        "NU-TLF-CTO-2-TX": "6234567890",
        "DS-OBS-DOM": "Junto a cementerio",
        "IN-SER-MTO-PMM": "N",
        "CO-OPD-VLAN-FTTH": "1234",
        "IN-PORTABILIDAD": "N",
    }
}
```

Response:
```json
{
  "id": 3438,
  "address_uid": "123456",
  "administrative_id": null,
  "crm_contact_label": null,
  "crm_customer_label": "Juan Perez Martinez",
  "crm_external_id": "PAM-12345",
  "crm_phone_label": "723456789",
  "owner_state": "VAL",
  "owner": "neba",
  "ppai": "17660007032755",
  "product": "ftth-residential",
  "remote_id": null,
  "service_profile": "F11",
  "state": "InProgress",
  "created": "2023-11-10T17:25:43.969635+01:00",
  "updated": "2023-11-10T17:25:44.034026+01:00",
  "planned": null,
  "reason": "",
  "order_id": "42:231110172544:",
  "last_state": null,
  "installation_info": {}
}
```
:::

#### NEBA Business service creation on occupied (without number portability)
There is a previous PTRO installation and the **IUA** is known.

::: details Usage example
Request URL (Method: **POST**): **`/api/v2/rubik/services`**

Request payload:
```json
{
    "owner": "neba",
    "address_uid": "123456",
    "product": "ftth-business",
    "service_profile": "F11",
    "ppai": "12220005001233",
    "crm_external_id": "PAM-12345",
    "crm_customer_label": "Nombre y apellidos de cliente",
    "crm_phone_label": "723456789",
    "extrainfo": {
        "NU-CMR-IUA": "723456789012",
        "DS-NOM-CDR-TEC": "Nombre coordinador tecnico",
        "DS-AP1-CDR-TEC": "Apellido coordinador tecnico",
        "NU-TLF-PPL-TEC-TX": "723456789",
        "DS-EMA-COO-TEC-PPL": "email@example.com",
        "NU-FAX-TX": "723456789",
        "NU-TLF-ALT-TEC-TX": "723456789",
        "DS-EMA-COO-TEC-ALV": "tech2@example.com",
        "NU-TLF-CTO-2-TX": "723456789",
        "DS-OBS-DOM": "Junto a cementerio",
        "IN-SER-MTO-PMM": "N",
        "CO-OPD-VLAN-FTTH": "1234",
        "IN-PORTABILIDAD": "N",
    }
}
```

Response:
```json
{
  "id": 3438,
  "address_uid": "123456",
  "administrative_id": null,
  "crm_contact_label": null,
  "crm_customer_label": "Juan Perez Martinez",
  "crm_external_id": "PAM-12345",
  "crm_phone_label": "723456789",
  "owner_state": "VAL",
  "owner": "neba",
  "ppai": "17660007032755",
  "product": "ftth-business",
  "remote_id": null,
  "service_profile": "F11",
  "state": "InProgress",
  "created": "2023-11-10T17:25:43.969635+01:00",
  "updated": "2023-11-10T17:25:44.034026+01:00",
  "planned": null,
  "reason": "",
  "order_id": "42:231110172544:",
  "last_state": null,
  "installation_info": {}
}
```
:::


## Service lifecycle

The lifecycle of a service in Rubik is based on the TMF622 Product Ordering API REST specification. These states, defined by TMF622, provide a clear structure for understanding the evolution of a service from start to finish.

The possible states handled by Rubik based on TMF622 are the following:

* **`Acknowledged`**: This is the initial state in which the service request is acknowledged. Rubik has validated the initial request and acts as a proxy to the wholesale operator's API.

* **`In Progress`**: The steps required to execute a service are being carried out by the wholesale operator.

* **`Pending`**: The service is in an incident state on the requesting operator's side. I have an incident to resolve, for example, the GESCAL is not valid.

* **`Held`**: The service is in an incident state on the wholesale operator's side. They have an incident to resolve, for example a failed PTRO installation because the customer was absent.

* **`Pending Cancellation`**: The service termination/cancellation has been requested, but there is still no response from the wholesale operator. The service can be cancelled at any stage of the process.

* **`Cancelled`**: The service has been cancelled or terminated.

* **`Completed`**: When the service meets all the requirements and finishes successfully, it reaches the completed state.

* **`Failed`**: If the service cannot be completed successfully due to a problem on the owner's side, it is marked as failed.

### Lifecycles in NEBA
#### Service creation without incidents
![NebaCreationOK](/img/api/rubik/alta_servicio_ok.png)

#### NEBA service creation with incidents
##### Incident with the NEBA API
If there is an incident with the NEBA API (for example: the certificate has expired), the service moves to the **Acknowledged** state. The requesting operator can retry establishing communication with the NEBA API.
![NebaCreationAPIIncident](/img/api/rubik/alta_servicio_incidencia_neba.png)


