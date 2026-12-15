---
title: Kermit | Concesiones DHCP
description: Consulta de las concesiones DHCP IPv4 e IPv6, con filtros, periodo y exportación.
lang: es-ES
prev: index
next: null
tags:
- krill2
- módulo
- kermit
- informes
- dhcp
- leases
- ipv4
- ipv6
---
# Kermit | Concesiones DHCP

Las listas de **Concesiones DHCP IPv4** y **Concesiones DHCP IPv6** muestran una concesión por fila: qué IP o prefijo se concedió, a qué equipo y cliente, y durante cuánto tiempo. Ambas funcionan igual; solo cambian las columnas y algunos filtros.

## Funciones comunes

### Periodo de consulta

Por defecto, cada lista muestra las concesiones que **empezaron en las últimas 24 horas**. El botón con el periodo (**Last 24 hours** en las capturas) abre el selector de fechas, con una selección rápida (última hora, 6, 12 o 24 horas, 7 o 30 días) y un rango personalizado con fecha y hora de inicio y de fin. El rango se aplica sobre el inicio de la concesión (filtros `starts__gte` y `starts__lte`).

::: tip Si la lista está vacía
En una red tranquila, el último día puede no tener concesiones. Entonces la lista indica *No hay concesiones* y ofrece **Ver los últimos 7 días**.
:::

El periodo se guarda en la dirección de la página, por lo que los contadores y las barras del [Inicio](/es/krill2/kermit/index.html) abren la lista ya con el periodo que cuentan.

### Búsqueda y filtros

La barra de búsqueda superior admite filtros con la forma `clave:valor`, y el periodo aparece en ella como filtros de fecha. Los filtros disponibles son:

| Filtro | Qué busca | IPv4 | IPv6 |
| --- | --- | :---: | :---: |
| `leased_address` | IP concedida | Sí | No |
| `address` | Dirección IP (y prefijo) | No | Sí |
| `remote_id` | Remote ID | Sí | No |
| `customer__name`, `customer__surname` | Nombre y apellido del cliente | Sí | Sí |
| `host_name`, `host_type`, `hardware`, `tech` | Nombre y tipo de host, hardware (MAC) y tecnología | Sí | Sí |
| `starts__gte`, `starts__lte` | Inicio de la concesión desde / hasta | Sí | Sí |

Además, cada lista tiene su propio acceso rápido, descrito más abajo.

### Columnas, orden y paginación

El selector de columnas, en la esquina de la tabla, permite mostrar u ocultar columnas. Las listas se ordenan pulsando las cabeceras y, por defecto, muestran primero las concesiones más recientes. Los tiempos de concesión se muestran en horas o, si pasan de 24, en días.

### Exportar a CSV

**Exportar esta página a CSV** descarga las filas que se ven en pantalla (la página actual), no todo el resultado. Está desactivado si la lista está vacía.

### Acciones sobre las filas

Los datos de cada fila son enlaces a otras aplicaciones:

| Dato | Qué hace |
| --- | --- |
| **Cliente** | *Abrir el cliente en ISP*: abre la ficha del cliente. |
| **Hardware** (MAC) | *Buscar el CPE en ISP*: abre la lista de CPEs de ISP filtrada por esa MAC. Solo en IPv4. |
| **Nombre del Host** | Abre ese CPE en Monitoring. Solo en IPv4. |

Las direcciones IP llevan además un botón para copiarlas.

## Concesiones IPv4

![Concesiones DHCP IPv4](/img/krill2/kermit/vue3/leases-ipv4.png)

Cada fila es una concesión IPv4. Las columnas son:

| Columna | Qué muestra |
| --- | --- |
| **Cliente** | Nombre y apellido del cliente. |
| **Remote ID** | Remote ID de la petición DHCP. |
| **Hardware** | MAC del equipo, con botón para copiarla. |
| **Nombre del Host** | Nombre del equipo. |
| **Tiempo de concesión** | Duración de la concesión. |
| **Inicio** | Fecha y hora de inicio. |
| **Fin** | Fecha y hora de fin. |
| **IP Concedida** | Dirección IP concedida, con botón para copiarla. |

### Filtrar por IP

El campo **IP Concedida** de la barra de herramientas filtra por la IP: escribe la dirección y pulsa **Intro**. La **x** del campo borra el filtro.

## Concesiones IPv6

![Concesiones DHCP IPv6](/img/krill2/kermit/vue3/leases-ipv6.png)

Cada fila es una concesión IPv6. Las columnas son:

| Columna | Qué muestra |
| --- | --- |
| **Cliente** | Nombre y apellido del cliente. |
| **Remote ID** | Remote ID de la petición DHCP. |
| **Inicio** y **Fin** | Fecha y hora de inicio y de fin. |
| **DUID** | Identificador DHCP del equipo. |
| **ID de Interfaz** | Identificador de la interfaz. |
| **Dirección IP** | Dirección IPv6, con botón para copiarla. |
| **Duración por defecto** | Duración por defecto de la concesión. |
| **Duración hasta renovar IP** | Tiempo hasta renovar la dirección. |
| **Prefijo** y sus duraciones (**Duración por defecto del prefijo**, **Duración hasta renovar IP del prefijo**) | Datos del prefijo delegado. |

Algunas columnas, como las de los prefijos, quedan a la derecha de la tabla; se ven desplazándola o ajustando las columnas visibles.

### Cuadro de filtros

En IPv6, el icono de filtros de la barra de herramientas abre un cuadro con cuatro campos: **Nombre de Cliente**, **Apellido de Cliente**, **Nombre del Host** y **Dirección IP**. Aceptar el cuadro aplica los valores a la lista y conserva el periodo.
