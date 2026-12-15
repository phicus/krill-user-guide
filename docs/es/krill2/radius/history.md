---
title: Radius | Historial
description: Consulta de sesiones PPPoE cerradas con filtros y rangos de fechas.
lang: es-ES
prev: sessions
next: ip-pools
tags:
- krill2
- módulo
- radius
- pppoe
- historial
- sesiones
---
# Radius | Historial

**Historial** muestra las sesiones que ya se han cerrado. Sirve para averiguar cuándo y por qué se desconectó un abonado, cuánto duró una sesión o qué IP tuvo en un momento dado.

![Historial de sesiones](/img/krill2/radius/vue3/history.png)

## La lista de sesiones cerradas

Cada fila es una sesión cerrada. Las columnas son:

| Columna | Qué muestra |
| --- | --- |
| **CPE** | Nombre del CPE en Krill. Pulsarlo abre ese CPE en Monitoring. |
| **Usuario** | Usuario con el que se marcó la sesión. |
| **Identificador de Cliente** | Identificador del equipo, normalmente su MAC, con botón para copiarlo. |
| **NAS** | IP del NAS que atendió la sesión. |
| **IP enmascarada** | IP que tuvo la sesión, con botón para copiarla. |
| **Inicio** | Fecha y hora de inicio. |
| **Fin** | Fecha y hora de cierre. Si la sesión no tiene fecha de fin, aparece un aviso *Sin finalizar*. |
| **Tiempo de sesión** | Duración de la sesión. |
| **Causa** | Causa de la desconexión (por ejemplo, `User-Request` o `Lost-Carrier`). |

Como en el resto de listas, el selector de columnas de la esquina de la tabla permite ocultar o mostrar columnas y la tabla se ordena pulsando las cabeceras. El orden por defecto es por usuario.

::: tip Un usuario concreto
Desde [Sesiones](/es/krill2/radius/sessions.html), pulsar el usuario de una sesión abre aquí el historial de ese usuario. Lo mismo hace el nombre de usuario de las **Últimas desconexiones** del [resumen](/es/krill2/radius/index.html).
:::

## Periodo de consulta

El Historial puede contener un volumen muy grande de sesiones, por lo que por defecto muestra solo las **últimas 24 horas**. El botón con el periodo (**Last 24 hours** en la captura, junto a los filtros) abre el selector de fechas.

![Selector de rango de fechas](/img/krill2/radius/vue3/history-tiempo.png)

- **Selección rápida**: última hora, 6 horas, 12 horas, 24 horas, 7 días o 30 días.
- **Rango personalizado**: fecha y hora de inicio y de fin. Debajo se muestra el rango seleccionado.
- **Aceptar** aplica el rango y **Cerrar** lo descarta.

El rango elegido se aplica como filtro sobre el **inicio** de la sesión (desde) y el **fin** de la sesión (hasta), y aparece en la barra de búsqueda.

::: warning Si no aparece una sesión
Si buscas una sesión y no sale, amplía el periodo: lo más habitual es que esté fuera del rango de fechas. Cuando no hay resultados, la lista indica *No hay sesiones cerradas. Ninguna sesión coincide con estos filtros en este rango de fechas.*
:::

## Buscar y filtrar

Admite los mismos filtros que [Sesiones](/es/krill2/radius/sessions.html) y, además, filtros por fecha. Se escriben en la barra de búsqueda con la forma `clave:valor`:

| Filtro | Qué busca |
| --- | --- |
| `username` | Usuario de la sesión |
| `framedipaddress` | IP asignada |
| `callingstationid` | Identificador del equipo (normalmente su MAC) |
| `krillcpename` | Nombre del CPE en Krill |
| `nasipaddress` | IP del NAS que atendió la sesión |
| `acctstarttime__gte`, `acctstarttime__lte` | Inicio de la sesión desde / hasta |
| `acctstoptime__gte`, `acctstoptime__lte` | Fin de la sesión desde / hasta |

El icono de filtros que hay junto a la barra de búsqueda abre un cuadro con un campo por filtro, incluidos los cuatro de fechas (**Session start ≥**, **Session start ≤**, **Session end ≥** y **Session end ≤** en la captura).

![Cuadro de filtros del historial](/img/krill2/radius/vue3/history-filtros.png)

::: tip Fechas en los filtros
El selector de periodo y el cuadro de filtros editan los mismos filtros de fecha. Al elegir un periodo con el selector, sustituye a los límites de fecha que hubiera.
:::

## Actualizar la lista

Como en Sesiones, el botón de refresco recarga la lista y el menú de refresco automático permite activar la recarga cada 30 segundos (viene desactivada). El historial es de solo consulta: no hay acciones sobre las filas.
