---
title: Radius | Grupos de IP
description: Estadísticas y direcciones de los grupos de IP de Radius y avisos de agotamiento.
lang: es-ES
prev: history
next: null
tags:
- krill2
- módulo
- radius
- pools
- ips
---
# Radius | Grupos de IP

**Grupos de IP** permite comprobar cuántas direcciones de cada grupo (*pool*) están en uso y cuáles son, para detectar a tiempo que un grupo se está agotando. Incluye grupos de IPs privadas, públicas y de NAT.

![Grupos de IP](/img/krill2/radius/vue3/ip-pools.png)

## Elegir un grupo

El selector **Seleccione grupo** de la barra de herramientas elige el grupo que se consulta. Al entrar se abre el primero, o el que indique el enlace (por ejemplo, el que se pulsa en el [resumen](/es/krill2/radius/index.html)). El grupo elegido se guarda en la dirección de la página.

Si no hay grupos, la pantalla indica *No hay grupos de IP disponibles*.

## Lista de direcciones

La tabla muestra las direcciones asignadas del grupo:

| Columna | Qué muestra |
| --- | --- |
| **IP enmascarada** | Dirección IP, con botón para copiarla. |
| **NAS** | IP del NAS al que se concedió. |
| **Usuario** | Usuario que tiene la dirección. |
| **Tiempo de expiración** | Fecha y hora hasta las que la concesión es válida. |
| **Identificador de Cliente** | Identificador del equipo, normalmente su MAC. |

La tabla se ordena pulsando las cabeceras (por defecto, por IP) y el selector de columnas permite ocultar columnas.

::: tip Direcciones expiradas
Las filas con la concesión caducada (o sin fecha de expiración) se muestran atenuadas y con un triángulo rojo (*La dirección IP ha expirado*) junto a la fecha.
:::

Si el grupo no tiene direcciones asignadas, la lista indica *No hay direcciones en este pool*.

## Estadísticas

El panel **Estadísticas** del lateral resume el grupo elegido con una gráfica de anillo y tres datos:

| Dato | Significado |
| --- | --- |
| **Usadas** | Direcciones en uso. |
| **Libres** | Direcciones libres y su porcentaje sobre el total. |
| **Total** | Direcciones totales del grupo. |

### Avisos de agotamiento

Sobre la gráfica aparece un aviso cuando quedan pocas direcciones libres:

| Aviso | Cuándo |
| --- | --- |
| **Atención** (amarillo) | Menos del 15 % de direcciones libres. |
| **Peligro** (rojo) | Menos del 5 % de direcciones libres. |

Son los mismos umbrales que usa el [resumen](/es/krill2/radius/index.html), así que ambas pantallas siempre coinciden sobre qué grupos están en riesgo.

## Actualizar

El botón de refresco recarga la lista y las estadísticas, y el menú de refresco automático permite activar la recarga periódica (viene desactivada). Esta pantalla no tiene búsqueda por filtros y es de solo consulta.
