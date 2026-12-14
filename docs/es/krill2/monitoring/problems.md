---
title: Monitoring | Problemas
description: Listado de problemas de Host y Servicios.
lang: es-ES
prev: alarms
next: matrix
tags:
- krill2
- módulo
- monitoring
- problems
---
# Monitoring | Problemas

La búsqueda predefinida **Problemas** funciona igual que [Alarmas](/es/krill2/monitoring/alarms) (problemas no gestionados, en estado hard y con impacto de negocio de 2 o más), pero aplicada a los problemas.

![MonitoringProblems](/img/krill2/monitoring/vue3/list-all.png)

::: tip
Se considera problema todo aquello que no esté **UP** de cara a los hosts y no esté **OK** para los servicios.
:::

Se ordena igualmente por impacto de negocio, de modo que lo más importante queda arriba, y se puede acotar con el resto de filtros (estado, grupo, tecnología, ubicación…).