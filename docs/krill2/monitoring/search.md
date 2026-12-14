---
title: Monitoring | Search and bookmarks
description: Filter syntax of the search bar and Matrix bookmarks.
lang: en-US
prev: /krill2/monitoring/cpe
next: /krill2/monitoring/glossary
tags:
- krill2
- module
- monitoring
- search
- filters
---
# Monitoring | Search and bookmarks

[[toc]]

## Searching with filters

The search field in the top bar accepts **free text** and **filters** of the form `key:value`, separated by spaces. When you type a key, the field offers its possible values. A `key:value` piece is only taken as a filter if the key exists; anything else is searched as free text. There is also a custom filters form with one field per filter (the settings icon next to the bar).

| Filter | Values | Example |
|---|---|---|
| `type` | `host`, `service`, `all` | `type:service` |
| `alarm`, `problem`, `critical`, `down`, `handled`, `acknowledged`, `downtime`, `checked` | `yes`, `no`, `true`, `false`, `1`, `0` | `problem:true handled:false` |
| `hardstate` | boolean | `hardstate:true` |
| `is`, `isnot` | `problem`, `alarm`, `handled`, `up`, `down`, `critical`, `warning`, `unreachable`, `unknown`, `pending`, `ack`, `downtime`, `ok`, `0`-`3` (`isnot` also accepts `soft`) | `isnot:ok` |
| `his`, `sis` | Same as `is`, applied only to hosts (`his`) or only to services (`sis`) | `sis:critical` |
| `businessimpact` (alias `bi`, `bp`) | Level 0-5 with optional operator | `bi:>=2` |
| `host`, `service`, `name` | Text | `host:cpe-0001` |
| `hostgroup` (`hg`), `servicegroup` (`sg`) | Group name | `hg:olt` |
| `tech` | `docsis`, `gpon`, `wimax`, `ghn`, `ethernet` | `tech:gpon` |
| `realm` | Three letters | `realm:abc` |
| `location`, `city`, `locality`, `postalcode`, `address`, `vendor`, `model`, `topology` | Text | `city:ejemplo` |
| `perf` | Metric, operator and number | `perf:pondesv>2.0` |
| `duration` | Operator and duration with unit `s`, `m`, `h`, `d`, `w` | `duration:>1h` |
| `reg`, `regtag`, `reghost`, `regstate`, `contains` | Regular expression or contained text | `reghost:^cpe` |

The business impact and `perf` operators are `=`, `>`, `<` and their combinations (`>=`, `<=`).

::: tip
Filters can be combined: `type:host tech:gpon isnot:up bi:>=3` lists the GPON hosts that are down with a business impact of 3 or more. Since the filter is saved in the URL, just copy the address to share the result.
:::

## Matrix bookmarks

The [Matrix](/krill2/monitoring/matrix) view comes with six predefined bookmarks in the side menu. All of them filter by services (`type:service`) and sort by business impact.

| Bookmark | Filter it applies |
|---|---|
| Service not OK | `type:service isnot:ok` |
| TR-069 problems | `type:service service:tr069 is:1` |
| PON deviation | `type:service perfdata:pondesv>2.0` |
| DOCSIS QoS | `type:service servicegroups:cpe_docsis service:qos isnot:0` |
| DOCSIS downstream | `type:service service:downstream isnot:0` |
| DOCSIS upstream | `type:service service:upstream isnot:0` |

![MonitoringMatrixBookmarks](/img/krill2/monitoring/vue3/list-matrix.png)

## Preferences that are remembered

- The layout of the home dashboard and its minimum business impact, in the browser.
- The automatic refresh of each screen, which is enabled or disabled from its header.
- The search, sort and page state of each list, in the URL.
