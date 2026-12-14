---
title: Monitoring | Tabla CWMP
description: Listado de sesiones TR069 de la red.
lang: es-ES
prev: smart-tree
next: host-events
tags:
- krill2
- módulo
- monitoring
- cwmp
- tr069
---
# Monitoring | Tabla CWMP

Vista que muestra la información de las sesiones de tr069 (CWMP) que Krill ha tenido con las diferentes ONUs/routers de la red

Se muestran en la tabal el cpeID, la dirección IP de la WAN de tr069, el fabricante del equipo, el modelo con el que se identifica, la versión de software del equipo, el tipo de sesión y la hora a la que empezó y terminó cada sesión.

Al hacer clic sobre el icono de la flecha izquierda para cada sesión, se despliegará el detalle de los datos recibidos para dicha sesión.
![MonitoringCWMP](/img/krill2/monitoring/vue3/list-cwmp.png)

::: tip
La tabla es filtrable por dirección, fabricante, modelo, versión de software, tipo y hora. Además, desde cada fila se puede ir a cualquier host de la lista pulsando en su nombre.
:::

Desplegando el menú de fechas se puede elegir el intervalo de tiempo en el que ver las sesiones. 
![MonitoringCWMPTiempo](/img/krill2/monitoring/vue3/list-cwmp-time.png)
