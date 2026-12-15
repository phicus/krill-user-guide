---
title: Plankton
description: "Ciclo de vida de los servicios GPON: qué se ha provisionado en cada ONU y qué ha pasado."
lang: es-ES
prev: null
next: services
tags:
- krill2
- módulo
- plankton
- gpon
- servicios
---
# Plankton

**Plankton** gestiona el ciclo de vida de los servicios GPON: qué se ha provisionado en cada ONU y qué ha pasado con ella. Para cada servicio permite ver sus datos, el historial de eventos de provisión y lanzar pruebas de diagnóstico sobre la OLT.

El menú lateral tiene dos entradas:

| Entrada | Qué muestra |
| --- | --- |
| **Plankton** (inicio) | Cuántos servicios hay en cada estado. Es esta página. |
| [**Servicios GPON**](/es/krill2/plankton/services.html) | La lista de servicios, la ficha de cada uno y el diagnóstico. |

## Estados de un servicio

Un servicio puede estar en uno de estos estados: **Activo**, **Pendiente**, **Viabilidad comprobada**, **Inactivo** o **Terminado**. El diagnóstico solo se puede lanzar sobre servicios **Activos**.

## El inicio

Bajo el título **Servicios GPON** se indica cuándo se actualizaron los datos por última vez. **Refrescar** los recarga y el icono de la derecha activa la actualización automática.

### Servicios por estado

Una fila de contadores muestra el número de servicios **Todos los servicios**, **Activo**, **Pendiente**, **Viabilidad comprobada** e **Inactivo**. Cada contador es un acceso directo a la lista de servicios con ese estado ya filtrado. Los servicios **Terminado** (en el grupo **Finalizados**) se muestran como una etiqueta bajo los contadores, que también abre la lista filtrada.

### Reparto por estado

Un gráfico de anillo, **Reparto por estado**, muestra qué proporción del total representa cada estado. **Ver todo** abre la lista completa. Si todavía no hay servicios, se indica con un mensaje.

Si alguna parte del panel no se puede cargar, el contador muestra **No disponible** y la cabecera avisa de cuántas partes han fallado; en el panel afectado hay un botón **Reintentar**. Al pie, **Ir a** ofrece un acceso a **Servicios GPON**.
