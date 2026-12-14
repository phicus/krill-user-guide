---
title: Monitoring
description: Qué falla en tu red, dónde y desde cuándo.
lang: es-ES
prev: null
next: alarms
tags:
- krill2
- módulo
- monitoring
---
# Monitoring

Monitoring te dice qué falla en tu red, dónde y desde cuándo, y te permite actuar desde la misma pantalla.

Trabaja con dos ideas: un **host** es un equipo vigilado (un router de cliente, una OLT, un switch…) y un **servicio** es una comprobación sobre ese host (si responde, qué señal recibe…).


## A dónde ir

Desde el menú lateral, puedes acceder a diferentes áreas:

| Quiero… | Voy a… |
|---|---|
| Saber qué es urgente | [Alarmas](/es/krill2/monitoring/alarms) y [Problemas](/es/krill2/monitoring/problems) |
| Ver qué grupos de equipos fallan | [Grupos de host](/es/krill2/monitoring/host-groups) |
| Ver qué zonas tienen problemas | [Sonar](/es/krill2/monitoring/sonar) |
| Ver los equipos en un mapa | [Mapa del mundo](/es/krill2/monitoring/worldmap) |
| Ver cómo se conectan entre sí | [Smart Tree](/es/krill2/monitoring/smart-tree) |
| Comparar equipos y métricas | [Matrix](/es/krill2/monitoring/matrix) |
| Ver las ONUs por aprovisionar | [ONUs sin aprovisionar](/es/krill2/monitoring/unprovisioned-onus) |
| Ver el estado de las ONUs de un PON | [Estado de los PONes](/es/krill2/monitoring/pon-status) |
| Revisar un equipo a fondo | [Host](/es/krill2/monitoring/host) o [CPE](/es/krill2/monitoring/cpe) |
| Saber qué ha pasado y cuándo | [Historial](/es/krill2/monitoring/history) |

Casi todas las pantallas usan el **buscador de la barra superior** ([cómo se usa](/es/krill2/monitoring/search)). Lo que buscas queda en la dirección de la página (url), así que copiar el enlace comparte lo mismo que estás viendo.

## La página de inicio

Resume la red en cinco paneles:

- **Resumen de la red**: cuántos hosts y servicios hay en cada estado.
- **Problemas de hosts** y **de servicios**: lo que sigue sin atender, lo más importante primero.
- **Historial de problemas**: los últimos cambios de estado.
- **Últimas notificaciones**: los últimos avisos enviados.

Arriba puedes elegir el **impacto de negocio mínimo**, de 0 (*Ninguno*) a 5 (*Crítico*): cuanto más alto, más importante es el equipo para tu servicio. Con un 3, solo verás lo de impacto 3 o más. Ahí también está el interruptor de **actualización automática**.

El menú de tres puntos permite reordenar los paneles, ocultarlos o cambiar su ancho. Se guarda en tu navegador, no para el resto de personas.


![MonitoringDashboard](/img/krill2/monitoring/vue3/dashboard-light.png)