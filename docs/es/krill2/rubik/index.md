---
title: Rubik
description: Gestión de servicios mayoristas contratados a otros operadores y de sus tickets de incidencia.
lang: es-ES
prev: null
next: /es/krill2/rubik/services
tags:
- krill2
- módulo
- rubik
- mutualización
- mutualizado
- bitstream
- mayorista
---
# Rubik

**Rubik** es la aplicación donde se gestionan los servicios mayoristas (*bitstream*) que el operador contrata a otros operadores, y los tickets de avería asociados a esos servicios. Desde ella se comprueba la cobertura de una dirección, se da de alta un servicio, se sigue su estado, se ejecutan diagnósticos y se abren incidencias con el operador que presta el servicio.

![Resumen de Rubik](/img/krill2/rubik/vue3/dashboard.png)

## Conceptos básicos

| Concepto | Qué es |
| --- | --- |
| **Owner** (operador) | El operador mayorista que presta el servicio. En los tickets de incidencia se le llama **Socio** (*partner*). |
| **Servicio** | Un acceso contratado a un owner para un cliente y una dirección concretos. Tiene un perfil de servicio, un estado y, cuando el owner lo comunica, una fecha de instalación planificada. |
| **Ticket de incidencia** | Una comunicación de avería al owner. Puede estar asociado a un servicio concreto. No todos los owners admiten tickets. |
| **Evento** | Cada registro de un cambio o de una operación sobre un servicio o un ticket: altas, modificaciones, diagnósticos, notificaciones del owner, etc. |
| **Cobertura** | La comprobación de que el owner puede dar servicio en una dirección. Es el primer paso para crear un servicio. |
| **IUA / GESCAL** | Códigos que identifican una dirección en el owner. Sirven para buscar la cobertura directamente (ver [Nuevo servicio](/es/krill2/rubik/new-service.html)). |

## Menú lateral

El menú ofrece, por este orden:

1. **Panel de control**: resumen de servicios y tickets por estado, con los últimos de cada tipo.
2. **Servicios**, con tres entradas:
    - **Ver servicios**: la [lista de servicios](/es/krill2/rubik/services.html).
    - **Nuevo servicio**: el [asistente de alta](/es/krill2/rubik/new-service.html).
    - **Kanban de servicios**: el [tablero de servicios](/es/krill2/rubik/services.html#vista-kanban).
3. **Tickets**, con dos entradas: **Ver tickets** y **Kanban de tickets**. Se describen en [Tickets de incidencia](/es/krill2/rubik/trouble-tickets.html).
4. [**Eventos**](/es/krill2/rubik/events.html): el historial de eventos de servicios y de tickets.

## Panel de control

El panel de control, titulado **Resumen de Rubik**, indica cuándo se actualizó por última vez. El botón **Actualizar** recarga los datos; la actualización automática es opcional y viene desactivada.

- **Servicios por estado**: una tarjeta por cada estado en el que hay que actuar (**Reconocido**, **Pendiente**, **En curso**, **Retenido**, **Cancelación pendiente** y **Fallido**), con el número de servicios. **Retenido** se resalta en ámbar y **Fallido** en rojo. Al pulsar una tarjeta se abre la lista de servicios filtrada por ese estado.
- **Tickets por estado**: lo mismo para tickets (**Enviado**, **Reconocido**, **En curso**, **Pendiente** y **Retenido**, este último resaltado).
- **Terminados**: bajo cada bloque, una fila de etiquetas con los estados en los que ya no queda nada por hacer y su recuento: **Cancelado** y **Completado** para servicios; **Rechazado**, **Resuelto**, **Cerrado** y **Cancelado** para tickets. También abren la lista filtrada.
- **Ir a**: accesos directos a la lista de servicios, el kanban de servicios, la lista de tickets, el kanban de tickets y los eventos.
- **Últimos servicios** y **Últimos tickets**: las cinco últimas filas de cada lista, ordenadas por última actualización (se puede cambiar el orden pulsando la cabecera de una columna). Cada tabla tiene su propio filtro por owner (o socio) y por estado, un botón de recarga y el botón **Ver todos los servicios** o **Ver todos los tickets**, que abre la lista completa con el mismo filtro. La tabla de servicios incluye el botón **Nuevo servicio**; la de tickets, **Nuevo ticket**, que solo aparece si algún owner admite tickets.

::: tip Contadores y filtros
Los contadores de las tarjetas son globales: cuentan los servicios y tickets de todos los owners y no cambian con los filtros de las tablas inferiores.
:::

::: warning Configuración de owners
Si la aplicación no consigue cargar la configuración de los owners, avisa de que los filtros por owner, la creación de tickets y los diagnósticos pueden estar incompletos.
:::

## Cómo se trabaja con las listas

Las listas de servicios, tickets y eventos funcionan igual:

- **Búsqueda.** El campo de búsqueda de la barra de herramientas filtra la lista. El texto se aplica al pulsar **Intro** o al borrar el campo. La barra de búsqueda global de la cabecera reconoce además los filtros `owner`, `partner`, `state` y `state_group` en formato `clave:valor`.
- **Filtros por owner (o socio) y por estado.** Son desplegables de la barra de herramientas; se quitan con la cruz del campo.
- **Filtros en la URL.** La búsqueda, los filtros, la página, el número de filas y el orden se guardan en la dirección de la página. Copiarla comparte el mismo resultado con un compañero.
- **Columnas.** El icono de columnas de la esquina de la tabla permite mostrar u ocultar columnas y **Restablecer columnas**. La elección se recuerda para cada lista.
- **Abrir en una pestaña nueva.** El icono del final de cada fila abre el servicio o el ticket en otra pestaña.
- **Exportar.** El botón **Exportar** ofrece **Exportar filtrado actual** (deshabilitado mientras no haya búsqueda ni filtros) y **Exportar todo**. Descarga un fichero CSV; conviene esperar en la pantalla mientras se genera.
- **Errores.** Si una lista no se puede cargar, lo indica con el botón **Reintentar**.
