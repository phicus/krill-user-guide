---
title: Monitoring | Grupos de Hosts
description: Listado de equipos agrupados por el tipo de host con un sumario de estados de cada uno.
lang: es-ES
prev: matrix
next: sonar
tags:
- krill2
- módulo
- monitoring
- host-groups
---
# Monitoring | Grupos de Hosts

Cada grupo de Icinga con su **recuento de hosts por estado**. Hay un buscador para localizar un grupo concreto. 

![MonitoringHostGroups](/img/krill2/monitoring/vue3/list-host-groups.png)

Se diferencia cada tipo de host en grupos y, en base a su estado, los pinta de un color.

::: tip
Los diferentes estados en función del color son:

   - Verde: quiere decir que están bien/alcanzable
   - Rojo: que tienen algún problema/caídos
   - Naranja: que algún servicio está alarmado
   - Azul: que el equipo no ha sido chequeado y está en un estado desconocido
   - Púrpura: que el servicio o host al que hace referencia está inalcanzable

Todos los colores pueden estar más tenues, indicando que esos equipos o servicios se encuentran controlados mediante un ACK o un Downtime.
:::


Cada número enlaza con [Todos los recursos](/es/krill2/monitoring/alarms) o con [Matrix](/es/krill2/monitoring/matrix) ya filtrada por ese grupo y estado, así que es un buen punto de partida para responder a «¿cuántas OLT están caídas?».
