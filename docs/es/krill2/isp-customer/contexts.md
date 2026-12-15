---
title: ISP Customer | Contextos
description: Listado y gestión de contextos de telefonía.
lang: es-ES
prev: cpe-profiles
next: null
tags:
- krill2
- módulo
- isp
- contextos
- teléfono
- pbx
- realm
---
# ISP Customer | Contextos

Un **contexto** agrupa líneas telefónicas y delimita a qué números pueden llamar. Cada línea POTS de un CPE tiene un contexto.

![Lista de contextos](/img/krill2/isp-customer/vue3/contexts.png)

## Qué muestra la lista

Cada fila es un contexto, con su **ID**, **Realm**, **Nombre** y **Núm. de Potses**, el número de líneas POTS que lo usan. La lista se puede ordenar por nombre.

## Gestionar contextos

- **Crear**: pulsa **Añadir nuevo Contexto**, escribe el nombre y confirma con **Añadir Contexto**.
- **Renombrar**: el lápiz de la columna **Acciones** abre el nombre para editarlo; se guarda con **Actualizar**.
- **Eliminar**: la papelera elimina el contexto tras pedir confirmación, o **Eliminar seleccionados** si se han marcado varios. La acción no se puede deshacer.

El contexto de una línea se elige en la ficha de su [CPE](/es/krill2/isp-customer/cpes.html#lineas-pots-del-cpe). La aplicación PBX también tiene una entrada **Contextos** que abre esta misma lista.

::: warning
Los contextos han de estar coordinados con los definidos en Krill mediante fichero.
:::
