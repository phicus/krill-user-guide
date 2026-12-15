---
title: PBX | Festivos
description: "Calendario de días festivos que aplican las PBXs: alta, edición y borrado."
lang: es-ES
prev: cdrs
next: contexts
tags:
- krill2
- módulo
- pbx
- festivos
---
# PBX | Días festivos

Los **días festivos** son los días en los que las PBXs aplican el destino de **Vacaciones** de sus llamadas entrantes. Esta lista es única para todas las PBXs y no depende del realm; después, cada PBX elige cuáles le aplican en su campo **Vacaciones** (ver [la ficha de la PBX](/es/krill2/pbx/pbxs.html#configuracion-principal)).

![Lista de días festivos](/img/krill2/pbx/vue3/holidays.png)

## La lista

Cada fila es un festivo. Las columnas son **Acciones** (lápiz para editar y papelera para eliminar), **ID**, **Día** y **Comentario**. La lista se ordena por **Día**.

El formato de la columna **Día** puede ser:

| Formato | Significa | Ejemplo |
| --- | --- | --- |
| `día/mes` | Un día, que se repite cada año. | `25/12` |
| `día/mes-día/mes` | Un rango de fechas, que se repite cada año. | `1/8-15/8` |
| `$easter$` | El festivo móvil de Semana Santa. El sistema calcula la fecha de cada año. | `$easter$` |

## Añadir un festivo

1. Pulsa **Añadir nuevo Día festivo…**.
2. En **Día**, elige la fecha con los botones de calendario del campo: el primero para un **día** concreto y el segundo para un **rango de fechas**. Confirma el selector con **Añadir día** o **Añadir rango de fechas**. El campo no se escribe a mano al crear.
3. Escribe el **Comentario**, la etiqueta que identifica el festivo.
4. Pulsa **Añadir Día festivo**.

El botón solo se habilita cuando hay día y comentario.

### Añadir Semana Santa

Para añadir el festivo móvil, pulsa **Añadir viernes santo** en el cuadro de alta: rellena el día con `$easter$` y un comentario, que puedes cambiar. Así no hay que calcular la fecha cada año. El botón se desactiva si ya existe un festivo `$easter$`.

## Editar un festivo

El lápiz de la fila abre el cuadro **Actualizar Día festivo**. Aquí el campo **Día** sí se puede escribir, con el formato de la tabla anterior, y el **Comentario** también. Guarda con **Actualizar**.

## Eliminar festivos

- La papelera de una fila elimina ese festivo tras pedir confirmación.
- Para eliminar varios, marca las casillas y pulsa **Eliminar seleccionados…**.

::: danger
Eliminar un festivo no se puede deshacer.
:::

::: tip
Cada PBX guarda su propia selección en el campo **Vacaciones**. Una PBX recién creada parte con todos los festivos definidos en ese momento.
:::
