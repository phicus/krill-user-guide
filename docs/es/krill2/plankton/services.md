---
title: Plankton | Servicios GPON
description: Lista de servicios GPON, ficha de servicio, línea de tiempo y diagnóstico.
lang: es-ES
prev: index
next: null
tags:
- krill2
- módulo
- plankton
- gpon
- diagnóstico
---
# Plankton | Servicios GPON

Esta pantalla lista los servicios GPON de Plankton y permite abrir el historial y el diagnóstico de cada uno.

## La lista de servicios

| Columna | Contenido |
| --- | --- |
| **ID administrativo** | Identificador del servicio. Pulsarlo abre su ficha. |
| **ID externo** | Identificador en el sistema externo (por ejemplo, el CRM). |
| **OLT** | La OLT donde está el servicio. Pulsar la etiqueta filtra la lista para ver solo los servicios de esa OLT. |
| **F/S/P · ONU** | Posición física: bastidor, ranura y puerto de la OLT, y número de ONU. |
| **Plantilla** | Plantilla de provisión del servicio. |
| **Remote ID** | Identificador remoto. Oculto por defecto. |
| **Estado** | Estado del servicio, con color. |
| **Creado** | Fecha de alta. Oculta por defecto. |
| **Actualizado** | Cuánto hace de su última actualización. |

El selector de columnas, en la esquina derecha de la cabecera, permite mostrar u ocultar columnas. La lista no se puede reordenar: las filas llegan en orden de creación.

### Buscar y filtrar

- **Estado.** El desplegable de la barra de la página filtra por estado y muestra cuántos servicios hay en cada uno.
- **OLT.** Pulsa la etiqueta de OLT de una fila para ver solo los servicios de esa OLT.
- **Buscador de la barra superior.** El texto libre busca en el ID administrativo, el ID externo, la OLT, el Remote ID, el estado y la plantilla. Además admite filtros `clave:valor` exactos: `state`, `olt_code`, `administrative_id`, `external_id`, `remote_id`, `template`, `frame`, `slot`, `port` y `onu_id` (los cuatro últimos, solo números).
- **Quitar filtros** aparece cuando hay algún filtro activo y los elimina todos.

### Vista previa

Pulsar una fila (fuera del ID administrativo) abre la ficha del servicio en un panel lateral, con las mismas pestañas que la ficha completa, sin salir de la lista. Mientras el panel está abierto, la tabla se reduce a las columnas OLT, posición y estado. El nombre del servicio, en la cabecera del panel, abre la ficha completa.

## La ficha del servicio

Al abrir un servicio, la cabecera muestra su ID administrativo, el estado, el ID externo (que se copia al pulsarlo) y dos botones: **Lanzar diagnóstico**, que abre la pestaña de diagnóstico (solo si el servicio está activo), y **Recargar el servicio**.

La ficha tiene tres pestañas.

### Resumen

- **Motivo del estado**: si el servicio tiene uno registrado, se muestra en un recuadro azul.
- **Datos**: ID administrativo, ID externo, OLT, F/S/P · ONU, plantilla, Remote ID, fechas de creación y actualización, e ID de Plankton.
- **Provisión actual**: lo que está provisionado ahora en la ONU: **Etiqueta**, **GEM**, **VLAN → VLAN de usuario**, **Tag**, **Tráfico entrada / salida**, **Prioridad** y el número de *service ports*. Si ningún evento ha provisionado todavía el servicio, se indica.

### Línea de tiempo

Muestra, con lo más reciente primero, los eventos del servicio: **Provisión**, **Reprovisión** y **Desprovisión**. Cada evento indica su acción (**Alta**, **Cambio** o **Baja**) y su estado (**Recibido**, **Pendiente**, **Completado**, **Rechazado** o **Fallido**).

Para cada cambio, la línea de tiempo recupera del registro de la API los **parámetros enviados** por el usuario que lo hizo, con el código HTTP y el tiempo de respuesta. Cada parámetro muestra su valor nuevo (**cambia a**) o que no varió (**sin cambio**). Esto permite saber quién cambió qué y por qué un cambio salió mal.

Algunas situaciones se señalan expresamente:

- Si el cambio es anterior al inicio del registro de la API, se indica que no hay parámetros disponibles.
- Si la llamada no aparece en el registro, también se indica.
- Las **llamadas sin evento** son llamadas a la API que no generaron ningún evento en el servicio; se muestran aparte.
- Si no se puede leer el registro de la API, los cambios se muestran sin sus parámetros.

::: tip
El detalle de las peticiones también está en [Logger | Reportes de API](/es/krill2/logger/api-reports.html).
:::

### Diagnóstico

La pestaña **Diagnóstico** lanza pruebas sobre la OLT para ese servicio.

::: warning Solo en servicios activos
Plankton solo lanza pruebas en servicios **Activos**. En cualquier otro estado, la pestaña lo indica («El diagnóstico necesita un servicio activo») y no permite lanzar nada.
:::

Para ejecutar una prueba:

1. En **Tests de diagnóstico**, elige el **Test** en el desplegable.
2. Si el test necesita un dato adicional, aparece un campo para escribirlo:
   - **IDs administrativos**: sepáralos con comas, espacios o punto y coma.
   - **Número de serie de la ONU**: el impreso en la ONU.
3. Pulsa **Lanzar**. Mientras corre, se muestra el tiempo transcurrido (**Ejecutando… n s**).
4. El resultado aparece bajo **Resultados**, con **OK** y el tiempo que tardó, o **Error** con el código y el motivo, si Plankton lo indica. Los resultados se muestran como lista de campos, y se conservan hasta que recargues la página.

La contraseña de la ONU, si el test la devuelve, aparece oculta. Para verla, pulsa **Mostrar la contraseña de la ONU** (y **Ocultar la contraseña de la ONU** para volver a taparla).

#### Tests disponibles

| Test | Qué hace |
| --- | --- |
| **Estado de la ONU y potencias ópticas** | Estado de la ONU y potencias ópticas en la OLT y en la ONU. |
| **Estado de la PON y de la ONU** | Estado de la PON y de la ONU, último cambio de estado y longitud de la fibra. |
| **Último registro y caída de la ONU** | Cuándo se registró y cuándo cayó la ONU por última vez, y por qué. |
| **Estado y errores de la PON** | Estado de la PON y sus errores en los últimos 15 minutos y en el último día. |
| **Datos de aprovisionamiento** | OLT, modelo, versión de software, posición y VLAN. |
| **Equipo de la ONU** | Tipo de ONU, versiones de hardware y software, número de serie y perfiles de tráfico. |
| **Verificar la ONU en la OLT** | Comprueba que la ONU está configurada en la OLT. |
| **Problemas en la PON** | Busca problemas en la PON comparando este servicio con otros. Pide los **IDs administrativos**. |
| **Estado de los servicios de una CTO** | Estado de los servicios de una CTO. Pide los **IDs administrativos**. |
| **Buscar una ONU por número de serie** | Busca una ONU por su número de serie. Pide el **Número de serie de la ONU**. |
| **Canales de TV activos** | Canales IPTV activos y flujos multicast. |
| **Estadísticas IGMP** | Estadísticas IGMP del servicio. |
| **IGMP snooping** | Estadísticas de IGMP snooping en la OLT. |
| **Verificar la TV en la OLT** | Comprueba la configuración de TV en la OLT. |
| **Reiniciar la ONU** | Reinicia la ONU. **Modifica la red.** |
| **Poner a cero las estadísticas IGMP** | Pone a cero las estadísticas IGMP en la OLT. **Modifica la red.** |

#### Tests que modifican la red

Dos tests se marcan con un aviso (**Modifica la red**) y piden confirmación antes de ejecutarse; el botón pasa a ser **Lanzar…**:

- **Reiniciar la ONU**: la ONU se reinicia y el cliente se queda sin servicio hasta que vuelve a arrancar. Confirma con **Reiniciar la ONU**.
- **Poner a cero las estadísticas IGMP**: los contadores IGMP del servicio en la OLT vuelven a cero y se pierden sus valores. Confirma con **Poner a cero**.

::: danger Antes de reiniciar una ONU
Reiniciar la ONU corta el servicio del cliente. Hazlo solo cuando sea necesario y, si es posible, avisando al cliente.
:::
