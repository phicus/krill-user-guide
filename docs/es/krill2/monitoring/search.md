---
title: Monitoring | Buscar y favoritos
description: Sintaxis de filtros de la barra de búsqueda y favoritos de Matrix.
lang: es-ES
prev: cpe
next: glossary
tags:
- krill2
- módulo
- monitoring
- búsqueda
- filtros
---
# Monitoring | Buscar y favoritos

[[toc]]

## Buscar con filtros

El campo de búsqueda de la barra superior acepta **texto libre** y **filtros** con la forma `clave:valor`, separados por espacios. Al escribir una clave, el campo ofrece sus valores posibles. Una pieza `clave:valor` solo se toma como filtro si la clave existe; cualquier otra cosa se busca como texto libre. También hay un formulario de filtros personalizados con un campo por filtro (el icono de ajustes junto a la barra).

| Filtro | Valores | Ejemplo |
|---|---|---|
| `type` | `host`, `service`, `all` | `type:service` |
| `alarm`, `problem`, `critical`, `down`, `handled`, `acknowledged`, `downtime`, `checked` | `yes`, `no`, `true`, `false`, `1`, `0` | `problem:true handled:false` |
| `hardstate` | booleano | `hardstate:true` |
| `is`, `isnot` | `problem`, `alarm`, `handled`, `up`, `down`, `critical`, `warning`, `unreachable`, `unknown`, `pending`, `ack`, `downtime`, `ok`, `0`–`3` (`isnot` admite además `soft`) | `isnot:ok` |
| `his`, `sis` | Igual que `is`, aplicado solo a hosts (`his`) o solo a servicios (`sis`) | `sis:critical` |
| `businessimpact` (alias `bi`, `bp`) | Nivel 0–5 con operador opcional | `bi:>=2` |
| `host`, `service`, `name` | Texto | `host:cpe-0001` |
| `hostgroup` (`hg`), `servicegroup` (`sg`) | Nombre de grupo | `hg:olt` |
| `tech` | `docsis`, `gpon`, `wimax`, `ghn`, `ethernet` | `tech:gpon` |
| `realm` | Tres letras | `realm:abc` |
| `location`, `city`, `locality`, `postalcode`, `address`, `vendor`, `model`, `topology` | Texto | `city:ejemplo` |
| `perf` | Métrica, operador y número | `perf:pondesv>2.0` |
| `duration` | Operador y duración con unidad `s`, `m`, `h`, `d`, `w` | `duration:>1h` |
| `reg`, `regtag`, `reghost`, `regstate`, `contains` | Expresión regular o texto contenido | `reghost:^cpe` |

Los operadores de impacto de negocio y de `perf` son `=`, `>`, `<` y sus combinaciones (`>=`, `<=`).

::: tip
Los filtros se pueden combinar: `type:host tech:gpon isnot:up bi:>=3` lista los hosts GPON caídos con impacto de negocio de 3 o más. Como el filtro se guarda en la URL, basta con copiar la dirección para compartir el resultado.
:::

## Favoritos de Matrix

La vista [Matrix](/es/krill2/monitoring/matrix) trae seis favoritos predefinidos en el menú lateral. Todos filtran por servicios (`type:service`) y ordenan por impacto de negocio.

| Favorito | Filtro que aplica |
|---|---|
| Servicio no OK | `type:service isnot:ok` |
| Problemas TR-069 | `type:service service:tr069 is:1` |
| Desviación PON | `type:service perfdata:pondesv>2.0` |
| DOCSIS QoS | `type:service servicegroups:cpe_docsis service:qos isnot:0` |
| DOCSIS downstream | `type:service service:downstream isnot:0` |
| DOCSIS upstream | `type:service service:upstream isnot:0` |

![MonitoringMatrixBookmarks](/img/krill2/monitoring/vue3/list-matrix.png)

## Preferencias que se recuerdan

- La distribución del dashboard de inicio y su impacto de negocio mínimo, en el navegador.
- La actualización automática de cada pantalla, que se activa o desactiva desde su cabecera.
- El estado de búsqueda, orden y página de cada lista, en la URL.
