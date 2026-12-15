---
title: Kermit | Informes
description: Resumen de las concesiones DHCP IPv4 e IPv6 que concede el servidor DHCP.
lang: es-ES
prev: null
next: leases
tags:
- krill2
- módulo
- kermit
- informes
- reporting
- dhcp
- leases
---
# Kermit | Informes

**Kermit** muestra las concesiones (*leases*) que concede el servidor DHCP, para saber qué equipo tiene qué IP y desde cuándo. En el lanzador de aplicaciones aparece como **Informes** (en inglés, **Reporting**).

![Resumen de Kermit](/img/krill2/kermit/vue3/dashboard.png)

::: tip Capturas
Las capturas de esta guía se han tomado con la interfaz en inglés y datos de prueba. En español, las etiquetas son las que se citan en el texto.
:::

## Conceptos básicos

| Concepto | Qué es |
| --- | --- |
| **Concesión** (*lease*) | La asignación temporal de una IP a un equipo por parte del servidor DHCP. Tiene un inicio, un fin y una duración. |
| **Concesión IPv4 / IPv6** | Cada protocolo tiene su propia lista, con sus propios datos. |
| **Cliente** | El cliente de [ISP](/es/krill2/isp-customer/) al que pertenece el equipo, cuando Krill lo conoce. |

## Menú lateral

El menú ofrece tres entradas:

1. **Inicio**: el resumen que se describe a continuación.
2. [**Concesiones DHCP IPv4**](/es/krill2/kermit/leases.html#concesiones-ipv4).
3. [**Concesiones DHCP IPv6**](/es/krill2/kermit/leases.html#concesiones-ipv6).

## Inicio

La pantalla de inicio muestra un acceso directo a cada lista (**Menu Shortcuts**): **IPv4 DHCP leases** y **IPv6 DHCP leases**.
