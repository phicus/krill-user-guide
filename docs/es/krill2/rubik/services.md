---
title: Rubik | Servicios
description: Lista, tablero kanban y ficha de los servicios mayoristas de Rubik.
lang: es-ES
prev: /es/krill2/rubik/
next: /es/krill2/rubik/new-service
tags:
- krill2
- módulo
- rubik
- mutualización
- mutualizado
- bitstream
- servicios
- kanban
---
# Rubik | Servicios

Un **servicio** es un acceso mayorista contratado a un owner para un cliente y una dirección. Esta página explica cómo encontrar servicios (lista y tablero kanban), cómo consultarlos y qué se puede hacer desde su ficha. El alta de un servicio nuevo se describe en [Nuevo servicio](/es/krill2/rubik/new-service.html).

## La lista de servicios

**Servicios > Ver servicios** abre la lista, ordenada por defecto por la última actualización.

![Lista de servicios](/img/krill2/rubik/vue3/services.png)

Las columnas son:

| Columna | Contenido |
| --- | --- |
| **#** | Identificador interno del servicio. |
| **Cliente** | Nombre del cliente. |
| **ID administrativo** | Identificador del servicio en el operador mayorista. |
| **Perfil** | Perfil de servicio contratado (por ejemplo, la velocidad). |
| **Owner** | El operador mayorista, como etiqueta de color. |
| **Estado** | Estado del servicio. Ver el [glosario de estados](#estados-de-un-servicio). |
| **Instalación planificada** | Fecha planificada de instalación. Si el owner todavía no la ha comunicado, muestra **Pendiente**. |
| **Creado** y **Actualizado** | Fechas de alta y de última modificación. |

Pulsar cualquier celda de una fila abre la ficha del servicio. El icono del final de la fila la abre en una pestaña nueva.

### Buscar y filtrar

La barra de herramientas ofrece, de izquierda a derecha:

- **Exportar**, con **Exportar filtrado actual** y **Exportar todo**. La primera opción solo está disponible si hay una búsqueda o un filtro activos.
- **Buscar servicios**: búsqueda de texto. Se aplica al pulsar **Intro**.
- **Filtrar por owner** y **Filtrar por estado**: desplegables que se pueden combinar. Al cambiar un filtro la lista vuelve a la primera página.
- **Nuevo servicio**: abre el [asistente de alta](/es/krill2/rubik/new-service.html).
- El botón de recarga (**Recargar servicios**).

La paginación está en el pie de la tabla (selector de elementos por página y flechas de página). Como en el resto de listas de Rubik, los filtros, la página y el orden se guardan en la URL y las columnas visibles se recuerdan; ver [Cómo se trabaja con las listas](/es/krill2/rubik/#como-se-trabaja-con-las-listas).

::: tip Exportar
**Exportar todo** descarga los servicios sin aplicar ningún filtro, hasta un máximo de 1000 filas.
:::

## Vista kanban

**Servicios > Kanban de servicios** presenta los mismos servicios como un tablero con una columna por grupo de estado.

![Tablero kanban de servicios](/img/krill2/rubik/vue3/services-kanban.png)

| Grupo | Qué agrupa |
| --- | --- |
| **Mis tareas** | En la captura, servicios en estado Pending y Acknowledged. |
| **En curso** | En la captura, servicios en estado InProgress. |
| **Incidencias** | En la captura, servicios en estado Held y Failed. |
| **Clientes** | En la captura, servicios en estado Completed. |
| **Baja** | Servicios cancelados o dados de baja (un servicio cancelado, por ejemplo, tiene el grupo de estado `down`). |

Cada columna indica en la cabecera cuántos servicios contiene y carga las tarjetas por tandas: el botón **Cargar más...** del final añade más. Si un grupo no se puede cargar, la columna lo indica y ofrece **Reintentar**; si está vacía, muestra **No hay servicios en este grupo**.

Cada tarjeta muestra:

- El número del servicio y la etiqueta del owner (al pasar el ratón por encima se ve el producto).
- El cliente.
- El ID administrativo, el perfil, el ID remoto y la instalación planificada, cuando existen.
- El estado del servicio, el estado que informa el owner (si lo hay) y la fecha de última actualización.
- El menú de tres puntos (**Acciones**), con las acciones que el owner permite en ese momento para el servicio.

La barra de herramientas es la de la lista (búsqueda, filtros por owner y estado, exportación y **Nuevo servicio**) más un interruptor, **Ocultar grupos vacíos**, que esconde las columnas sin servicios.

::: tip Filtrar desde las tarjetas
Pulsar la etiqueta del owner, el estado o el estado del owner de una tarjeta aplica ese valor como filtro. El filtro por estado del owner aparece como una etiqueta en la barra de herramientas y se quita con su cruz; volver a pulsar la etiqueta de la tarjeta también lo quita.
:::

### Panel lateral

Pulsar una tarjeta abre un panel lateral con un resumen del servicio, sin salir del tablero:

- La cabecera con el número, el owner y el producto, la fecha de actualización y un icono (**Abrir detalle del servicio**) que abre la ficha completa.
- El estado, el estado del owner y el **ID administrativo** (al pulsarlo se copia al portapapeles).
- El botón **Actualizar servicio** y el menú **Acciones**.
- Los bloques **Detalles**, **Tickets de incidencia** (si el owner los admite y el servicio tiene alguno), **Historial de eventos** y **Dirección**.

## La ficha del servicio

Abrir un servicio muestra su ficha. En la cabecera aparecen la flecha para volver, el nombre del cliente, el número del servicio, el owner y el estado.

![Ficha de servicio](/img/krill2/rubik/vue3/service-detalle.png)

### Botones de la cabecera

| Botón | Para qué sirve |
| --- | --- |
| **Editar** | Abre el formulario de edición del servicio. |
| **Actualizar servicio** | Vuelve a enviar el servicio a Krill: crea su CPE si no existe o lo actualiza. Al terminar avisa con **Actualización del servicio solicitada**. |
| **Crear ticket de incidencia** | Abre el formulario de [nuevo ticket](/es/krill2/rubik/trouble-tickets.html#crear-un-ticket) con el servicio ya asociado. Solo aparece si el owner admite tickets. |
| Menú de tres puntos | Las acciones que el owner permite sobre el servicio en este momento. |
| Recarga (**Recargar servicio**) | Vuelve a leer el servicio y sus datos asociados. |

Si algún dato asociado (eventos, tickets, CTOs, tags o historiales) no se ha podido cargar, la ficha lo avisa con el nombre de las secciones afectadas y un botón **Reintentar**.

### Pestaña Servicio

Agrupa la información en bloques:

| Bloque | Campos |
| --- | --- |
| **Cliente** | **Cliente**, **ID externo**, **Dirección**, **Teléfono** e **Información contacto**. |
| **Fechas** | **Creado**, **Actualizado** y **Planificación** (instalación planificada). |
| **Servicio** | **Operador** (el owner), **Estado**, **Estado del operador**, **Grupo de estado**, **Perfil de servicio**, **Producto**, **PPAI**, **ID remoto**, **ID interno**, **ID administrativo**, **UID de dirección**, **ID orden** y **Motivo**. |
| **Dirección** | La dirección con la que se dio de alta el servicio: código postal, localidad, ciudad, provincia, tipo y nombre de vía, número y, si existen, escalera, piso y puerta. |
| **Acciones disponibles** | Las acciones que el owner permite en ese momento; se ejecutan al pulsarlas. Si el servicio tiene un CPE asociado, incluye un enlace **Ir a** con su identificador interno, que abre el CPE en ISP. |
| **Información de instalación** y **Otros datos** | Solo aparecen si el owner ha comunicado datos de ese tipo. |

Si el owner aún no ha confirmado el estado del servicio, la pestaña muestra el aviso **Estado pendiente de confirmación por el propietario del servicio**.

::: tip Las acciones dependen del owner
Los nombres y el número de acciones (por ejemplo, modificar datos, confirmar o reportar una incidencia) los define el owner y cambian según el estado del servicio. Una acción que no es posible en el estado actual no aparece.
:::

### Editar un servicio

**Editar** abre el cuadro **Editar servicio** con el formulario del propio servicio.

1. Modifica los campos necesarios. Mientras haya cambios sin guardar aparece la etiqueta **Cambios sin guardar**.
2. Pulsa **Guardar**. Si necesitas volver a los valores originales, usa **Descartar cambios**.
3. Al guardar, la ficha se recarga y muestra **Servicio guardado correctamente**.

Si cierras el cuadro con cambios pendientes, la aplicación pide confirmación antes de descartarlos. Si el servicio no tiene un formulario editable disponible, el cuadro lo indica.

### Pestaña Eventos

Además de esta pestaña, la pantalla global de [Eventos](/es/krill2/rubik/events.html) recoge los eventos de todos los servicios.

La pestaña **Eventos** tiene dos zonas:

- Una tabla con **Acción**, **Tipo**, **Usuario** y **Fecha** de cada evento del servicio. Cada fila se puede desplegar con **Ver el detalle** para consultar los datos intercambiados.
- Una línea de tiempo, **Historial de eventos**, con los eventos más recientes primero. Cada entrada se clasifica en una categoría y se puede desplegar con **Ver detalle** para ver qué campos cambiaron (los valores borrados se marcan como **vaciado**).

Las categorías de la línea de tiempo son: **Alta del servicio**, **Actualización de datos**, **Modificación**, **Baja**, **Diagnóstico**, **Acción**, **Propuesta de activación**, **Notificación del operador**, **Sincronización automática**, **Error de ordering** y **Evento** (cualquier otro). Cuando una operación falla se marca como **Error de comunicación con el operador**, **Rechazado por el operador** o **Error**.

### Pestaña Diagnósticos

Aparece cuando el owner tiene diagnósticos o acciones configurados para el servicio.

- La columna de la izquierda lista los **Diagnósticos disponibles** (consultas, como un test de configuración o la señal óptica) y las **Acciones disponibles** (operaciones que actúan sobre el equipo del cliente). Si no hay ninguno, indica **No hay ninguno disponible**.
- Al elegir uno, el panel de la derecha pide confirmación: **Ejecutar diagnóstico** o **Ejecutar acción**. Si necesita datos que el servicio no tiene, muestra primero un formulario que se envía con **Enviar**.
- Las acciones muestran además el aviso de que se ejecutarán sobre el servicio inmediatamente y piden comprobar que es el correcto.
- El resultado aparece con la etiqueta **Correcto** o **Error**, la hora de lanzamiento (**Lanzado el**) y el botón **Volver a ejecutar**. En las acciones, volver a ejecutar vuelve a pedir confirmación.
- Pulsar **Diagnósticos disponibles** o **Acciones disponibles** abre su historial (**Histórico de diagnósticos** o **Histórico de acciones**), con **Tipo**, **Usuario**, **Estado**, **Mensaje** y **Fecha**.

::: warning Acciones sobre el equipo del cliente
Las acciones actúan sobre el equipo real del cliente. Comprueba el servicio antes de confirmar.
:::

### Otras pestañas

Estas pestañas solo aparecen si hay datos que mostrar:

- **Tickets de incidencias**: los tickets asociados al servicio (si el owner los admite), con las mismas columnas que la [lista de tickets](/es/krill2/rubik/trouble-tickets.html).
- **CTOs**: **Código CTO**, **Owner** y **Creado** de las CTOs asociadas al servicio.
- **Tags**: **Nombre** y **Valor** de las etiquetas del servicio.

## Estados de un servicio

Los estados de un servicio son los siguientes. En las listas, el tablero y las fichas el estado se muestra tal y como lo devuelve el sistema (en inglés, por ejemplo `InProgress`); en el panel de control se traduce.

| Estado (panel de control) | Valor en listas y fichas | Observaciones |
| --- | --- | --- |
| **Reconocido** | `Acknowledged` | Estado en el que hay que actuar; color naranja. |
| **Pendiente** | `Pending` | Estado en el que hay que actuar; color naranja. |
| **En curso** | `InProgress` | Estado en el que hay que actuar; color azul. |
| **Retenido** | `Held` | Requiere atención; color rojo y tarjeta ámbar en el panel de control. |
| **Cancelación pendiente** | `PendingCancellation` | Estado en el que hay que actuar; color naranja. |
| **Fallido** | `Failed` | Se trata como incidencia; color rojo y tarjeta roja en el panel de control. |
| **Cancelado** | `Cancelled` | Estado terminado; color rojo. |
| **Completado** | `Completed` | Estado terminado; color verde. |

::: tip Significado exacto
El significado detallado de cada estado depende del proceso del owner. Además del estado del servicio, la ficha muestra el **Estado del operador**, el que informa el propio owner.
:::
