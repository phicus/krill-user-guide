---
title: Monitoring | Histórico
description: Histórico de cambios de estado y envío de notificaciones.
lang: es-ES
prev: host-events
next: host
tags:
- krill2
- módulo
- monitoring
- history
---
# Monitoring | Histórico

Registro de lo que ha ocurrido en la red: los **cambios de estado** de los hosts y servicios, o las **notificaciones** que Icinga ha generado por ellos, dentro de un rango de fechas.

![MonitoringHistory](/img/krill2/monitoring/vue3/list-history.png)

::: tip 
Puedes Filtrar por tipo de resultado, nombre de host y de servicio, rango de fechas y filtros avanzados. También puedes exportar a CSV el listado visualizado.
:::

## Estados y notificaciones

El selector de la barra superior alterna entre dos listados:

- **Estados**: cada cambio de estado, con el host, el servicio, el estado actual y el anterior, el tipo de estado (soft o hard), el intento y la salida de la comprobación.
- **Notificaciones**: cada aviso generado, con su tipo, si se ha notificado a algún contacto y la salida.

Los tipos de notificación son: problema, problema admitido, recuperación, personalizado, inicio y fin de intermitencia (*flapping*), e inicio, fin y eliminación de parada.

::: tip
En *Notificaciones*, la casilla de la columna de contactos indica si **se notificó a algún contacto**. La vista no muestra por qué medio se envió el aviso (correo, Slack, móvil…).
:::

