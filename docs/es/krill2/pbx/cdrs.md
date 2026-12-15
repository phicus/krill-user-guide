---
title: PBX | CDRs
description: "Registro de llamadas (CDRs) de la telefonía de Krill: consulta, filtros y actualización automática."
lang: es-ES
prev: pbxs
next: holidays
tags:
- krill2
- módulo
- pbx
- cdrs
- llamadas
---
# PBX | CDRs

Un **CDR** (*call detail record*) es el registro de una llamada. La entrada **Llamadas** del menú lateral muestra los CDRs de las llamadas que entran y salen del servicio de telefonía integrado en Krill, dentro de un rango de fechas.

![Lista de CDRs](/img/krill2/pbx/vue3/cdrs.png)

## La lista de llamadas

Cada fila es una llamada. Las columnas son:

| Columna | Qué muestra |
| --- | --- |
| **Hora de inicio** | Fecha y hora a la que empezó la llamada. |
| **CPE** | El CPE de la llamada. Pulsarlo abre ese CPE en Monitoring. Si no se conoce, muestra `-`. |
| **Fuente** | El número de origen. Pulsarlo filtra la lista por ese número. |
| **Destino** | El número de destino. Pulsarlo filtra la lista por ese número. |
| **Duración** | Para las llamadas respondidas, el tiempo facturable (con un icono de teléfono); para el resto, la duración de la llamada. |
| **Disposición** | Cómo terminó: **Respondida**, **Sin respuesta**, **Ocupada** o **Fallida**, con su icono y color. |

Pulsar una fila la despliega y muestra todos los atributos del registro. El selector de columnas de la esquina de la tabla permite mostrar u ocultar columnas.

::: tip Una pantalla, todas las llamadas
Por defecto la lista muestra las llamadas de **todos los CPEs** (el título indica **CDRS Todos los CPEs**) y de **hoy**.
:::

## Elegir el periodo

El botón con el rango de fechas de la cabecera abre el selector **Seleccionar rango de fechas**:

![Selector de rango de fechas](/img/krill2/pbx/vue3/cdrs-tiempo.png)

- **Selección rápida**: **Última hora**, **Últimas 6 horas**, **Últimas 12 horas**, **Últimas 24 horas**, **Últimos 7 días** y **Últimos 30 días**.
- **Rango personalizado**: **Fecha y hora de inicio** y **Fecha y hora de fin**. El recuadro **Rango seleccionado** muestra el resultado.

Confirma con **Aceptar**. Si el inicio es posterior al fin, el selector avisa de que el rango no es válido.

## Filtrar las llamadas

El botón **Filtros Avanzados** abre un cuadro con tres filtros:

| Filtro | Qué hace |
| --- | --- |
| **Plan** | El resultado de la llamada: **- Todas las llamadas -**, **Respondidas**, **No respondidas**, **Fallida** u **Ocupada**. |
| **Fuente** | Número de origen. |
| **Destino** | Número de destino. |

**Aceptar** aplica los filtros y vuelve a la primera página. **Restablecer filtros** quita los filtros y deja el periodo en el día de hoy.

Además, pulsar un número de las columnas **Fuente** o **Destino** aplica ese número como filtro al instante. Los filtros y el periodo se guardan en la dirección de la página, de modo que se pueden compartir.

## Actualización automática

El botón **Actualización automática: cada 60s** de la cabecera indica que la lista se recarga sola cada 60 segundos. Está activada por defecto; al pulsarlo pasa a **Actualización automática: deshabilitado**. El botón de actualizar de la cabecera recarga la lista en cualquier momento.

## Llamadas de un CPE

Si se llega a esta pantalla desde un CPE de Monitoring, la lista queda filtrada por él y el título muestra el nombre del CPE. Su menú ofrece **Ver Host**, que vuelve al CPE, y **Ver todas las entradas de CDRs**, que quita ese filtro y muestra todas las llamadas.
