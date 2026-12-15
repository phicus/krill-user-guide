---
title: Logger | Log del Admin
description: Consulta de las acciones hechas en la administración de Krill.
lang: es-ES
prev: index
next: api-reports
tags:
- krill2
- módulo
- logger
- admin
- auditoría
---
# Logger | Log del Admin

El **Log del Admin** recoge las acciones hechas desde la administración de Krill: qué usuario añadió, cambió o borró qué objeto, y cuándo. Es la herramienta para responder a preguntas como «¿quién borró este CPE?» o «¿cuándo se cambió este cliente?».

![Log del Admin](/img/krill2/logger/vue3/admin-logs.png)

## La lista

Cada fila es una acción. Por defecto se muestran las de las **últimas 24 horas**, de la más reciente a la más antigua.

| Columna | Contenido |
| --- | --- |
| **Fecha** | Momento exacto de la acción. Pulsar la cabecera cambia el orden. |
| **Usuario** | Quién la hizo. Si no consta usuario, se muestra *Servidor local*. |
| **Acción** | *Añadido* (verde), *Cambiado* (ámbar) o *Borrado* (rojo). |
| **Tipo de contenido** | El tipo de dato afectado, por ejemplo `Isp \| cpe` o `Authentication and Authorization \| user`. |
| **Objeto** | El nombre del objeto afectado, por ejemplo el nombre de un CPE. |

El selector de columnas, en la esquina derecha de la cabecera, permite ocultar o mostrar columnas. Al pie de la tabla se elige cuántas filas se ven por página y se navega entre páginas.

### Ver el detalle de una acción

La flecha del extremo izquierdo de cada fila la despliega y muestra el **Mensaje de cambio**: qué campos se modificaron. Por defecto se presenta como una lista legible de campo y valor. El botón **Ver sin formato** muestra el texto tal como lo guardó el sistema y **Ver legible** vuelve a la lista. Si la acción no guardó ningún detalle, se indica **Sin datos**.

## Elegir el periodo

El botón con el periodo activo (por defecto **Últimas 24 horas**) abre el cuadro **Seleccionar rango de fechas**:

![Selector de rango de fechas](/img/krill2/logger/vue3/admin-logs-tiempo.png)

- En **Selección rápida** se elige **Última hora**, **Últimas 6 horas**, **Últimas 12 horas**, **Últimas 24 horas**, **Últimos 7 días** o **Últimos 30 días**.
- En **Rango personalizado** se escriben la **Fecha y hora de inicio** y la **Fecha y hora de fin**. El cuadro muestra el **Rango seleccionado** y avisa si la fecha de inicio no es anterior a la de fin.
- Pulsa **Aceptar** para aplicar el periodo.

## Filtrar

Hay dos formas de filtrar, que se pueden combinar:

- **Buscador de la barra superior.** Admite filtros con la forma `clave:valor`. Las claves disponibles son `user`, `change_message`, `content_type`, `object_repr`, `action_flag` y las dos fechas límite. El icono de filtros que hay junto al buscador abre un cuadro con un campo por filtro y los botones de limpiar y buscar; una insignia indica cuántos filtros hay activos (el periodo cuenta como dos).

  ![Cuadro de filtros del Log del Admin](/img/krill2/logger/vue3/admin-logs-filtros.png)

- **Filtros Avanzados** (icono de ajustes de la barra de la página). Abre un cuadro más corto con **Usuario**, **Tipo de contenido**, **Objeto** y **Acción** (*Todos*, *Añadido*, *Cambiado* o *Borrado*). **Aceptar** aplica el filtro y **Restablecer filtros** lo quita. El periodo elegido se conserva.

::: tip Ejemplo
Para saber quién borró un CPE: filtra **Acción** por *Borrado* y **Tipo de contenido** por `cpe`, y amplía el periodo a **Últimos 7 días** o **Últimos 30 días**.
:::

## Exportar a CSV

**Exportar esta página a CSV** descarga las filas que se ven en ese momento (la página actual, con los filtros y el periodo aplicados) en un archivo `AdminLogs_<fecha>.csv`. Si necesitas más filas, aumenta antes el número de filas por página. El botón está deshabilitado cuando la lista está vacía.

El icono de refrescar de la barra recarga los datos.
