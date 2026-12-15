---
title: PBX | Contextos
description: Los contextos de llamada que usan las PBXs y las líneas POTS, gestionados desde ISP.
lang: es-ES
prev: holidays
next: null
tags:
- krill2
- módulo
- pbx
- contextos
- isp
---
# PBX | Contextos

Un **contexto** es un conjunto de reglas de llamada que delimita a qué números se puede llamar. Se asigna a las líneas POTS de los CPEs y también a cada PBX, en su campo **Contextos** (ver [la ficha de la PBX](/es/krill2/pbx/pbxs.html#configuracion-principal)).

Los contextos no se gestionan dentro de la aplicación PBX. Su entrada **Contextos** del menú lateral abre la misma lista que la aplicación **ISP**, donde se crean, renombran y eliminan:

![Lista de contextos](/img/krill2/pbx/vue3/contexts.png)

La pantalla muestra, por cada contexto, su **ID**, **Realm**, **Nombre** y **Núm. de Potses**. Para crear, renombrar o eliminar contextos, consulta [ISP Customer | Contextos](/es/krill2/isp-customer/contexts.html).

::: warning
Los contextos han de estar coordinados con los definidos en Krill mediante fichero.
:::
