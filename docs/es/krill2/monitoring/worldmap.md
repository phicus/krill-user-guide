---
title: Monitoring | Worldmap
description: Mapa mundial con posición de los diversos equipos de la red.
lang: es-ES
prev: pon-status
next: smart-tree
tags:
- krill2
- módulo
- monitoring
- worldmap
---
# Monitoring | Worldmap

Los hosts del filtro posicionados sobre un mapa. Dependiendo de su estado, se pintarán de un color u otro. 

![MonitoringWorldmap](/img/krill2/monitoring/vue3/list-worldmap.png)

Al abrirlo sin búsqueda, el mapa muestra solo los equipos del grupo core con business impact 2 o superior, dando como resultado los equipos principales de la red.

::: tip
Si la búsqueda devuelve más resultados que el límite, solo se dibujan los primeros y un aviso lo indica que hay que acotar el filtro. Los hosts sin coordenadas se cuentan aparte.
:::

Opciones del mapa:

- Mostrar los datos del cliente.
- Mostrar el nombre del host.
- Ajustar el zoom a los marcadores / zoom automático.
- Centrar en la posición del usuario.
- Mostrar u ocultar las NAPs.
