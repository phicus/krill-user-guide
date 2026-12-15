---
title: ISP Customer | POTs
description: Listado de líneas telefónicas.
lang: es-ES
prev: cpes
next: cpe-profiles
tags:
- krill2
- módulo
- isp
- potses
- telefonía
- realm
---
# ISP Customer | POTs

Un **POT** (POTS, *Plain Old Telephone Service*) es una línea telefónica de un CPE. Esta lista reúne todas las líneas del realm elegido para verlas de un vistazo y llegar rápido a su edición.

![Lista de POTs](/img/krill2/isp-customer/vue3/pots.png)

## Qué muestra la lista

| Columna | Contenido |
| --- | --- |
| **Nº puerto** | El puerto telefónico del CPE al que corresponde la línea. El que está en uso aparece resaltado. |
| **Cliente** y **CPE** | El cliente y el CPE al que pertenece. Cada uno es un enlace a su ficha. |
| **CLI** | El número de teléfono de la línea. |
| **Etiqueta** | Nombre o identificador de la línea. |
| **Usuario SIP** y **Contraseña SIP** | Credenciales de registro. |
| **Ext. PBX** | Si la línea es una extensión de la PBX virtual. |
| **Contexto** | El contexto de llamada que se le aplica. |
| **Idioma** | Español, inglés, francés, alemán, italiano, portugués o catalán. |
| **DTMF**, **Buzón de Voz**, **Contraseña Buzón** y **Perfil de facturación** | Resto de ajustes de la línea, disponibles en el selector de columnas. |

La lista admite **Exportar a CSV**, el selector de **Realm** y la selección de varias filas para **Eliminar seleccionados**.

## Crear o modificar una línea

Las líneas **no se añaden desde esta lista**: se crean y se editan en la ficha del [CPE](/es/krill2/isp-customer/cpes.html#lineas-pots-del-cpe) al que pertenecen. El lápiz de la columna **Acciones** lleva directamente a esa ficha.
