---
title: Rubik | Eventos
description: Historial de eventos de servicios y tickets de Rubik en un rango de fechas.
lang: es-ES
prev: /es/krill2/rubik/trouble-tickets
next: null
tags:
- krill2
- módulo
- rubik
- mutualizado
- bitstream
- eventos
- historial
---
# Rubik | Eventos

**Eventos** es el historial de todo lo que ha ocurrido en los servicios o en los tickets de incidencia: altas, modificaciones, bajas, notificaciones del owner, sincronizaciones automáticas, etc. Sirve para auditar quién hizo qué y cuándo, y para localizar operaciones fallidas. Cada servicio y cada ticket tiene además su propia pestaña de eventos en su ficha.

![Eventos de servicios](/img/krill2/rubik/vue3/events.png)

## Elegir qué se muestra

La barra superior permite acotar la lista:

- **Servicios** y **Tickets**: alternan entre los eventos de servicios y los de tickets. Cada vista recuerda su propio orden.
- **Filtrar por owner**: limita la lista a un owner. Se quita con la cruz del campo.
- **Rango de fechas**: la etiqueta de la derecha (por defecto, **Últimos 7 días**) abre el selector de fechas.
- El botón de recarga actualiza la lista y el icono de columnas permite mostrar u ocultar columnas.

### El selector de rango de fechas

![Selector de rango de fechas](/img/krill2/rubik/vue3/events-tiempo.png)

El cuadro **Seleccionar rango de fechas** ofrece dos maneras de elegir el periodo:

- **Selección rápida**: **Última hora**, **Últimas 6 horas**, **Últimas 12 horas**, **Últimas 24 horas**, **Últimos 7 días** y **Últimos 30 días**.
- **Rango personalizado**: **Fecha y hora de inicio** y **Fecha y hora de fin**. El apartado **Rango seleccionado** resume el periodo elegido.

Pulsa **Aceptar** para aplicar el rango o **Cerrar** para descartarlo. Si la fecha de inicio no es anterior a la de fin, el selector avisa de que el rango no es válido. Si el rango no contiene eventos, la lista muestra **No hay eventos en este rango de fechas**.

## Columnas

| Vista | Columnas |
| --- | --- |
| **Servicios** | **Owner**, **Servicio**, **Tipo**, **Fecha** y **Usuario**. |
| **Tickets** | **Socio**, **Ticket**, **Tipo**, **Fecha** y **Usuario**. |

- **Servicio** y **Ticket** son botones que abren la ficha correspondiente.
- **Tipo** es el nombre de la operación, por ejemplo `CHECK-INPROGRESS`, `OWNER-NOTIFICATION-PATCH`, `ISP-MODIFY`, `ISP-CANCEL`, `SERVICE-CREATE` o `SERVICE-PARTIAL_UPDATE`.
- **Usuario** es quien lanzó la operación. Las operaciones automáticas aparecen con el usuario del proceso que las ejecutó (por ejemplo, `rubik-sync` en la captura).
- Cada fila se despliega con la flecha de la primera columna, o pulsándola, y muestra en formato JSON el resto de datos del evento.

La lista está ordenada por defecto por fecha, de más reciente a más antigua, y se pagina en el pie de la tabla.
