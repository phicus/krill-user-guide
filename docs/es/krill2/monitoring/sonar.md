---
title: Monitoring | Sónar
description: Listado de localizaciones de la red.
lang: es-ES
prev: host-groups
next: unprovisioned-onus
tags:
- krill2
- módulo
- monitoring
- sonar
---
# Monitoring | Sónar

Vista de operaciones que muestra de un vistazo **qué ubicaciones de la red tienen problemas**. Hay una tarjeta por cada ubicación, con el color de su peor estado, y al abrirla se ven sus problemas sin salir de la pantalla.

![MonitoringSonar](/img/krill2/monitoring/vue3/list-sonar.png)

## Cómo leer una tarjeta

Cada tarjeta muestra el **nombre** de la ubicación, el **número de CPEs** que dependen de ella (aparece un indicador de carga hasta que se calcula) y una franja inferior con iconos que resumen sus problemas.

El **color** de la tarjeta lo marca el peor estado de los equipos de la ubicación que aún no están gestionados:

| Color | Significado |
| --- | --- |
| Verde | Todo funciona. |
| Rojo | Hay hosts caídos (*Down*). |
| Púrpura | Hay hosts inalcanzables (*Unreachable*). |
| Naranja | Hay hosts en estado desconocido, o servicios críticos sin que el host falle. |

La franja inferior resume qué problemas tiene la ubicación **que nadie ha gestionado todavía**. Solo aparecen los iconos que hacen falta: si la ubicación está limpia, la franja queda vacía.

Con la cuadrícula pequeña, la franja muestra hasta tres iconos, sin números:

- **Un icono para los hosts**, que indica el peor estado entre los hosts con problemas: círculo con exclamación (*Down*), lupa sobre un documento (*Unreachable*) o círculo con interrogante (*Unknown*).
- **Un icono para los servicios**, que indica el peor estado entre los servicios con problemas: círculo con exclamación (*Critical*), triángulo de aviso (*Warning*) o círculo con interrogante (*Unknown*).
- **Un icono de botiquín (🏥)** si hay problemas **gestionados**, es decir, que ya tienen un reconocimiento (ACK) o un tiempo de inactividad (*downtime*).

Con la cuadrícula grande, en lugar de un icono por categoría se muestra cada estado con su **número exacto**, en este orden y ocultando los que valen cero:

| Icono | Qué cuenta |
| --- | --- |
| Círculo con exclamación | Hosts *Down* |
| Círculo con exclamación | Servicios *Critical* |
| Lupa sobre un documento | Hosts *Unreachable* |
| Triángulo de aviso | Servicios *Warning* |
| Círculo con interrogante | Hosts y servicios *Unknown*, sumados |
| Botiquín (🏥) | Problemas gestionados (con ACK o *downtime*), de hosts y de servicios |

Los problemas gestionados no se cuentan en los demás iconos: aparecen solo en el botiquín. Al pasar el ratón por encima de la franja aparece el desglose completo de hosts y servicios.

::: tip
Una ubicación puede seguir en verde y mostrar un icono de aviso: significa que tiene servicios en *Warning*, que no llegan a cambiar el color de la tarjeta pero conviene revisar.
:::

Otros detalles de la tarjeta:

- Al pasar el ratón sobre el **nombre** se muestra el comentario de la ubicación.
- El icono **ⓘ** indica que la ubicación tiene notas; se leen al pasar el ratón.

## Detalle de una ubicación

Al hacer clic en una tarjeta se abre un **panel lateral** (a pantalla completa en móvil) con:

- **Mapa** de la ubicación con sus problemas pendientes. Cada marcador abre el host o servicio en una pestaña nueva.
- **Comentarios** de la ubicación.
- **Contadores de hosts y servicios** por estado. Al pulsar uno se abre el listado de *All* ya filtrado por esa ubicación y ese estado.
- **Problemas**: hasta 20 problemas no gestionados de la ubicación (con impacto de negocio 2 o superior), con el texto de salida y el tiempo que llevan así. Desde el menú ⋮ de cada uno se puede **reconocer** o **programar un downtime**, o quitarlos si ya existen.
- Botón **Ir a la localización**, que abre *All* filtrado por esa ubicación.

## Barra superior

- **Buscador**: filtra las tarjetas por nombre o comentario.
- **Ordenar por**: número de CPEs (por defecto), nombre o problemas. Con *problemas* las ubicaciones peores aparecen primero: hosts caídos, inalcanzables, desconocidos y, después, servicios críticos, en aviso y desconocidos.
- **Actualización automática**: los datos se refrescan solos, y se puede cambiar el intervalo o pausarlo. El número de CPEs se actualiza aparte, cada 5 minutos.
- Menú **⋮ Opciones**:
  - Cambiar el **tamaño de la cuadrícula** (más grande muestra los contadores por estado).
  - **Mostrar u ocultar** el número de CPEs.
  - Activar o silenciar el **sonido**.

Estas preferencias (orden, tamaño, CPEs y sonido) se guardan en tu usuario.

## Sonido de alerta

Cuando una ubicación **empieza a tener problemas**, Sónar reproduce un sonido. Es útil en pantallas de operaciones que se miran de reojo. Se puede silenciar desde el menú ⋮ si se prefiere.
