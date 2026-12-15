---
title: Radius
description: Sesiones PPPoE conectadas, historial de sesiones cerradas y estado de los grupos de IP.
lang: es-ES
prev: null
next: sessions
tags:
- krill2
- módulo
- radius
- oratio
- pppoe
- sesiones
- pools
- ips
---
# Radius

**Radius** es la aplicación donde se ve quién está conectado ahora mismo, se desconectan sesiones y se comprueba que los grupos de direcciones IP no se agotan. Internamente se conoce como **Oratio** y en el lanzador de aplicaciones aparece como **Radius**.

![Resumen de Radius](/img/krill2/radius/vue3/dashboard.png)

::: tip Capturas
Las capturas de esta guía se han tomado con la interfaz en inglés y datos de prueba. En español, las etiquetas son las que se citan en el texto.
:::

## Conceptos básicos

| Concepto | Qué es |
| --- | --- |
| **Sesión** | La conexión PPPoE de un abonado. Está *conectada* mientras sigue activa y pasa al historial cuando se cierra. |
| **NAS** | El equipo de red (concentrador) que atiende la sesión. Cada sesión indica su IP. |
| **IP enmascarada** (*Framed IP*) | La dirección IP que Radius ha concedido a la sesión. |
| **Identificador de Cliente** (*Calling Station ID*) | Identifica al equipo del abonado, normalmente su MAC. |
| **Grupo de IP** (*pool*) | Un conjunto de direcciones IP de las que Radius reparte a las sesiones. |

## Menú lateral

El menú ofrece, por este orden:

1. **Radius**: el resumen que se describe a continuación.
2. [**Sesiones**](/es/krill2/radius/sessions.html): las sesiones conectadas, para consultarlas y desconectarlas.
3. [**Historial**](/es/krill2/radius/history.html): las sesiones ya cerradas.
4. [**Grupos de IP**](/es/krill2/radius/ip-pools.html): estadísticas y direcciones de cada grupo.

## Resumen

La pantalla de inicio de Radius muestra un acceso directo a cada apartado del menú (**Menu Shortcuts**): [Sesiones](/es/krill2/radius/sessions.html), [Historial](/es/krill2/radius/history.html) y [Grupos de IP](/es/krill2/radius/ip-pools.html).

## Cómo se trabaja con las listas

Las listas de Radius (Sesiones, Historial y Grupos de IP) comparten varias funciones:

- **Búsqueda y filtros.** La barra superior admite filtros `clave:valor` y el icono de filtros que hay junto a ella abre un cuadro con un campo por filtro.
- **Filtros en la URL.** La página, el número de filas, el orden y los filtros se guardan en la dirección de la página. Copiarla comparte el mismo resultado con un compañero.
- **Columnas.** El selector de columnas, en la esquina de la tabla, permite mostrar u ocultar columnas.
- **Actualizar.** El botón de refresco recarga la lista y el indicador de la cabecera informa de cuándo se actualizó por última vez. El menú de refresco automático permite activarlo; viene desactivado.
- **Copiar valores.** Las IP y los identificadores de cliente llevan un botón para copiarlos.
