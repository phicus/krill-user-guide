---
title: Monitoring | Estado de los PONes
description: Estado en tiempo real de las ONUs de cada PON, navegando el árbol OLT → PON.
lang: es-ES
prev: unprovisioned-onus
next: worldmap
tags:
- krill2
- módulo
- monitoring
- pon
- onus
---
# Monitoring | Estado de los PONes

Consulta **en tiempo real** el estado de las ONUs de un PON concreto, navegando por el árbol de OLTs.

![MonitoringPonStatus](/img/krill2/monitoring/vue3/list-pon-status.png)

## Cómo usarla

1. En el árbol de la izquierda, localiza la **OLT** (hay un buscador encima del árbol) y despliégala.
2. Elige uno de sus **PONes**. Si el PON tiene salida de comprobación, se muestra junto al título.
3. A la derecha aparece la tabla con sus ONUs. Los datos se piden al equipo en ese momento, no son un histórico.

La selección queda en la dirección de la página (`olt` y `pon`), así que se puede compartir el enlace.

## Qué muestra la tabla

ID de la ONU, modelo, número de serie, nombre, estado, estado de registro, última fecha de conexión y desconexión, y los niveles **Dnrx** y **Uptx**. Desde cada fila se puede ir a la ficha del CPE.

Sobre la tabla hay dos botones: uno abre la ficha de la **OLT** y otro la del **servicio del PON**.

## Actualización

La tabla tiene botón de refresco y actualización automática configurable.

::: tip
Desde la ficha de un CPE, de una OLT o de un servicio de PON hay enlaces a esta pantalla. En ese caso se abre **solo la tabla de ese PON**, sin el árbol.
:::
