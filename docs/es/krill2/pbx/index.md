---
title: PBX
description: Gestión de las centralitas virtuales de los clientes, sus llamadas y sus días festivos.
lang: es-ES
prev: null
next: pbxs
tags:
- krill2
- módulo
- pbx
- centralita
- cdrs
- festivos
---
# PBX

**PBX** es la aplicación donde se gestionan las centralitas virtuales de los clientes: sus números de entrada (DDIs), cómo se atienden las llamadas, los horarios, los días festivos y el registro de llamadas.

![Resumen de PBX](/img/krill2/pbx/vue3/dashboard.png)

## Conceptos básicos

- **PBX**: La centralita virtual de un cliente. Cada PBX pertenece a un cliente y no tiene nombre propio: se identifica por su cliente y por su número.
- **DDI**: Un número de entrada de la PBX. Cada DDI decide a dónde va la llamada que recibe.
- **Extensión**: Una línea POTS del cliente marcada como **Ext. PBX** en su CPE. Es lo que suena cuando una llamada llega a un DDI, a un grupo o a una cola.
- **Grupo**: Un conjunto de extensiones que suenan a la vez.
- **Cola**: Una cola de espera de llamadas atendida por varias extensiones.
- **Recepcionista**: Un menú de voz que atiende la llamada y lleva al llamante a un destino según la tecla que pulse.
- **Horario**: Franjas por día de la semana que separan las llamadas «dentro del horario» de las «fuera del horario».
- **Día festivo**: Un día (o un rango de fechas) en el que las PBXs aplican el destino de vacaciones.
- **CDR**: El registro de una llamada.

::: tip Antes de crear una PBX
Las extensiones salen de las líneas POTS del cliente. Si el cliente todavía no tiene líneas marcadas como **Ext. PBX**, créalas antes en la ficha de su [CPE](/es/krill2/isp-customer/cpes.html#lineas-pots-del-cpe).
:::

## Menú lateral

El menú ofrece, por este orden:

1. **Inicio PBX**: resumen del día.
2. [**PBXs**](/es/krill2/pbx/pbxs.html): las centralitas de los clientes, su edición y su esquema.
3. [**Llamadas**](/es/krill2/pbx/cdrs.html): el registro de llamadas (CDRs).
4. [**Días festivos**](/es/krill2/pbx/holidays.html): el calendario de festivos que aplican las PBXs.
5. [**Contextos**](/es/krill2/pbx/contexts.html): abre la lista de contextos de ISP.

## Inicio

La pantalla de inicio de PBX muestra un acceso directo a cada apartado del menú (**Menu Shortcuts**): PBXs, Llamadas (CDRs), Días festivos y Contextos.

## Cómo se trabaja con las listas

Las listas de PBX (PBXs, Llamadas y Días festivos) funcionan como las del resto de módulos:

- **Filtros en la URL.** La página, el número de filas, el orden y los filtros se guardan en la dirección de la página. Copiarla comparte el mismo resultado con un compañero.
- **Columnas.** El selector de columnas, en la esquina de la cabecera de la tabla, permite mostrar u ocultar columnas.
- **Selección múltiple.** En PBXs y Días festivos, las casillas de la primera columna permiten borrar varias filas a la vez con **Eliminar seleccionados**.
- **Borrados.** Los borrados de las listas piden confirmación y no se pueden deshacer.
