---
title: Rubik | Tickets de incidencia
description: Lista, kanban, creación y seguimiento de los tickets de incidencia con los operadores mayoristas.
lang: es-ES
prev: /es/krill2/rubik/new-service
next: /es/krill2/rubik/events
tags:
- krill2
- módulo
- rubik
- mutualizado
- tickets
- incidencias
- bitstream
- kanban
---
# Rubik | Tickets de incidencia

Los **tickets de incidencia** (*trouble tickets*) permiten comunicar una avería al owner, que en este contexto se llama **Socio**. Un ticket puede estar asociado a un servicio concreto o abrirse de forma general. No todos los owners admiten tickets: el botón **Nuevo ticket** solo aparece si al menos uno los admite.

## La lista de tickets

**Tickets > Ver tickets** abre la lista, ordenada por defecto por la última actualización.

![Lista de tickets](/img/krill2/rubik/vue3/tickets.png)

> La captura muestra la lista sin tickets (**No hay incidencias**, con el texto *Nada coincide con estos filtros*), por lo que solo se ven la barra de herramientas y las cabeceras de la tabla.

Las columnas son:

| Columna | Contenido |
| --- | --- |
| **#** | Identificador interno del ticket. |
| **IUA** | Identificador de la dirección o del objeto afectado en el owner. |
| **Cliente** y **Dirección** | Cliente y UID de dirección del servicio asociado. No se pueden ordenar. |
| **Socio** | El operador mayorista, como etiqueta de color. |
| **Estado** | Estado del ticket. Ver el [glosario de estados](#estados-de-un-ticket). |
| **Prioridad** | **Alta**, **Media**, **Baja** o **Sin prioridad**. |
| **Tipo** y **Síntoma** | Tipificación de la incidencia. |
| **Creado** y **Actualizado** | Fechas de alta y de última modificación. |

La barra de herramientas ofrece **Exportar** (**Exportar filtrado actual** y **Exportar todo**), **Buscar tickets**, **Filtrar por socio**, **Filtrar por estado**, **Nuevo ticket** y la recarga. Funcionan como en la [lista de servicios](/es/krill2/rubik/services.html#buscar-y-filtrar).

::: tip Tickets que esperan respuesta
Un ticket cuyo último comentario espera respuesta nuestra se marca con un icono de comentario junto a su número y su fila se muestra en negrita. Al pasar el ratón por el icono (**Último comentario pendiente de respuesta**) se ve quién escribió el comentario, cuándo y el texto.
:::

El icono de tres puntos del final de la fila es el menú de acciones del ticket y el icono contiguo lo abre en una pestaña nueva. Pulsar cualquier celda abre la ficha.

::: tip Datos de la exportación
El fichero exportado incluye, además de las columnas de la lista, los tiempos que el ticket ha pasado en los estados **In Progress**, **Resolved** y **Pending** (en días) y el **Tipo de cierre**.
:::

## Vista kanban

**Tickets > Kanban de tickets** muestra los tickets como un tablero con cinco columnas: **Revisión**, **En curso**, **En espera**, **Cerrado** y **Cancelado**.

![Tablero kanban de tickets](/img/krill2/rubik/vue3/tickets-kanban.png)

> La captura corresponde a un entorno sin tickets: todas las columnas muestran **No hay tickets en este grupo**.

Funciona igual que el [kanban de servicios](/es/krill2/rubik/services.html#vista-kanban): contador por columna, **Cargar más**, **Reintentar** si un grupo no se carga, filtros, exportación e interruptor **Ocultar grupos vacíos**. Cada tarjeta muestra el número del ticket, el socio, la IUA, el cliente, el servicio asociado, el ID administrativo, el tipo, una parte de la descripción, el estado, la severidad y la fecha de actualización; también el icono de respuesta pendiente y el menú de acciones. Pulsar el socio o el estado de una tarjeta filtra por ese valor.

Pulsar una tarjeta abre un panel lateral con el asunto, los datos del ticket, los comentarios y el cuadro para escribir uno nuevo. El icono **Abrir detalle del ticket** abre la ficha completa.

## Crear un ticket

Pulsa **Nuevo ticket** (en la lista, el kanban o el panel de control) para abrir el cuadro **Nuevo ticket de incidencia**.

::: tip Desde un servicio
El ticket también se puede crear desde la [ficha de un servicio](/es/krill2/rubik/services.html#botones-de-la-cabecera) o desde el [asistente de nuevo servicio](/es/krill2/rubik/new-service.html#crear-un-ticket-si-algo-falla). En esos casos el socio ya viene elegido y, desde la ficha, el ticket queda asociado al servicio.
:::

| Campo | Para qué sirve |
| --- | --- |
| **Socio** (obligatorio) | El owner al que se dirige el ticket. Si solo hay uno, viene elegido. |
| **Prioridad** | **Alta**, **Media** o **Baja**. Por defecto, Baja. |
| **Número de clientes afectados** | Número entero, de 0 en adelante. |
| **Tipo de ticket** y **Síntoma** (obligatorios) | La tipificación de la incidencia. Según el socio, son listas con las opciones del owner o campos libres. |
| **Descripción de la incidencia** (obligatorio) | Resumen del problema. Máximo 1000 caracteres. |
| **Comentarios** | Información adicional. Máximo 4000 caracteres. |
| **Archivos adjuntos** | Hasta cinco imágenes, con el botón **+** (**Añadir imagen**). Se reducen de tamaño antes de enviarse y se pueden quitar con **Quitar imagen**. Si se adjuntan imágenes, el comentario es obligatorio. |

Cuando el socio tiene un catálogo de tipos, junto a los campos de tipo y síntoma aparecen dos botones: **Localizar códigos de tipos de tickets**, que abre un buscador guiado (**Servicio**, **Tipo**, **Tipificación**, **Problema** y **Síntoma**, con el botón **Seleccionar**), y **Restablecer códigos de tipos de tickets**.

Al terminar pulsa **Crear**. La aplicación avisa con **El ticket se ha creado correctamente** y refresca la lista. Si falla, el cuadro se mantiene abierto con los datos escritos para poder corregirlos.

## La ficha del ticket

Pulsar un ticket abre su ficha, con el cliente como título, el número del ticket y su ID administrativo. A la derecha de la cabecera están el menú de acciones, las fechas de creación y de actualización y el botón de recarga. Tiene dos pestañas: **Ticket** y **Eventos**.

### Pestaña Ticket

- El **Asunto**, que es la descripción de la incidencia.
- Una fila de datos con el socio, el estado y los siguientes indicadores: un enlace **Servicio** al servicio asociado (**Ir al servicio**); el **ID administrativo** y la **IUA**, que se copian al portapapeles al pulsarlos; la **Severidad**; los **Clientes afectados**, coloreados según su número; y otros datos como el **Tipo de problema** o el **Alcance**, cuando existen.
- Los **Comentarios**: una línea de tiempo con los comentarios del ticket y los eventos de su ciclo de vida. Las entradas se clasifican como **Alta del ticket**, **Modificación**, **Comentario**, **Cancelación**, **Cierre**, **Información adicional solicitada** o **Evento**. Cada una se puede desplegar con **Ver detalle**, que muestra los campos que cambiaron (**Estado**, **Estado en el operador**, **ID administrativo**, **Ámbito**, **Severidad**, **Tipo de avería**, **Descripción** y **Clientes afectados**). Las operaciones rechazadas se marcan como **Rechazado por el operador**, **Petición no válida** o **Error**.
- El cuadro **Nuevo comentario**, con el botón de adjuntar fichero (**Adjuntar fichero**, hasta cinco) y, debajo, un botón por cada acción que el owner permite en el estado actual del ticket.

Las acciones de comentario posibles son estas; en cada momento solo se ofrecen las que corresponden al estado del ticket:

| Acción | Para qué sirve |
| --- | --- |
| **Solicitar información** | Pide más datos al owner. |
| **Enviar información requerida** | Responde a una petición de información del owner. |
| **Enviar información (no requerida)** | Aporta información sin que el owner la haya pedido. |
| **Solicitar resolución** | Pide al owner que dé el ticket por resuelto. |
| **Aceptar resolución** y **Rechazar resolución** | Responden a una resolución propuesta por el owner. |
| **Solicitar cancelación** | Pide cancelar el ticket. |
| **Aceptar cancelación** y **Rechazar cancelación** | Responden a una cancelación propuesta por el owner. |
| **Cerrar por garantía** | Cierra el ticket por garantía. |
| **Cerrar/Cancelar ticket** | Cierra o cancela el ticket. |

Si no hay ninguna acción disponible, el cuadro de comentarios lo indica con **No hay acciones disponibles para comentar este ticket en su estado actual** y queda deshabilitado. Al enviar un comentario aparece **Comentario enviado correctamente**.

### Pestaña Eventos

Muestra una tabla con los eventos del ticket y, a su lado, el **Historial de eventos** como línea de tiempo con lo más reciente primero. Si el ticket aún no tiene eventos, lo indica.

## Estados de un ticket

| Estado (panel de control) | Valor en listas y fichas | Observaciones |
| --- | --- | --- |
| **Enviado** | `Submitted` | Estado en el que hay que actuar; color azul. |
| **Reconocido** | `Acknowledged` | Estado en el que hay que actuar; color verde. |
| **En curso** | `InProgress` | Estado en el que hay que actuar; color azul. |
| **Pendiente** | `Pending` | Estado en el que hay que actuar; color naranja. |
| **Retenido** | `Held` | Se resalta en el panel de control: queda a la espera de nosotros; color naranja. |
| **Rechazado** | `Rejected` | Estado terminado; color rojo. |
| **Resuelto** | `Resolved` | Estado terminado; color verde. |
| **Cerrado** | `Closed` | Estado terminado; color gris. |
| **Cancelado** | `Cancelled` | Estado terminado; color rojo. |

::: tip Significado exacto
Como en los servicios, el detalle de cada estado depende del proceso del owner. El estado se muestra tal como lo devuelve el sistema (en inglés) en listas, tablero y fichas, y traducido en el panel de control.
:::
