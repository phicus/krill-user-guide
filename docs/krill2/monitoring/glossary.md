---
title: Monitoring | Glossary
description: Terms used in Monitoring.
lang: en-US
prev: /krill2/monitoring/search
next: null
tags:
- krill2
- module
- monitoring
- glossary
---
# Monitoring | Glossary

| Term | Meaning |
|---|---|
| Host | Monitored device: CPE, OLT, router, switch, AP... |
| Service | A specific check on a host (for example `tr069`, `downstream`, `qos`) |
| Hard / soft state | *Hard*: the state has been confirmed after several checks. *Soft*: not yet |
| Alarm | Unhandled problem that requires attention |
| Handled | Problem already acknowledged or inside a scheduled downtime |
| Acknowledge | Mark a problem as seen so it no longer counts as pending |
| Downtime | Period in which an element is not watched for alarm purposes |
| Business impact | Level from 0 to 5 indicating how important an element is for the service |
| Flapping | Repeated state changes in a short time |
| CPE | Device at the customer's home |
| OLT, PON, ONU | GPON head-end, its optical tree and the customer's terminal device |
| NAP | Optical access point of the distribution network |
| TR-069 / CWMP | Protocol with which the ACS manages the CPEs |
| ACS | Server that manages the CPEs through TR-069 |
| Realm | Domain or logical network an element belongs to |
| Dnrx / Uptx | Downstream received power and upstream transmitted power, in dBm |
| Perfdata | Numeric metrics returned by a check |
