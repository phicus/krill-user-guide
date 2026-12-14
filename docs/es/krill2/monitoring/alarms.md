---
title: Monitoring | Alarmas
description: Qué requiere tu atención ahora mismo.
lang: es-ES
prev: /es/krill2/monitoring/
next: problems
tags:
- krill2
- módulo
- monitoring
- alarms
---
# Monitoring | Alarmas

Búsqueda predefinida que muestra lo más urgente de tu red: equipos que están caídos y servicios en estado crítico que nadie ha atendido todavía. Aparecen ordenadas de más a menos importantes.

![MonitoringAlarms](/img/krill2/monitoring/vue3/list-all.png)

Para que algo cuente como alarma tiene que cumplir tres condiciones:

- Que el fallo esté **confirmado** (estado hard): ya se ha comprobado varias veces.
- Que **nadie lo haya gestionado**: ni reconocido ni en parada programada.
- Que tenga un **impacto de negocio de 2 o más**.

::: tip
Un host se considera alarma cuando está **DOWN** y un servicio cuando está en estado **CRITICAL**. Un servicio en *warning* no es una alarma, pero sí aparece en [Problemas](/es/krill2/monitoring/problems).
:::

El número rojo junto a Alarmas en el menú indica cuántas hay ahora.

## Qué puedes hacer

- Cambiar entre ver **hosts**, **servicios** o ambos.
- Agrupar los resultados por impacto de negocio, host, estado o servicio.
- Afinar con el buscador de la barra superior, por ejemplo por tecnología o ubicación. Hay ejemplos en [Buscar y favoritos](/es/krill2/monitoring/search).
- Abrir cualquier fila para ver el equipo en su [ficha de host](/es/krill2/monitoring/host).
