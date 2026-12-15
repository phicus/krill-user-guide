---
title: Logger | Reportes de API
description: Consulta de las peticiones recibidas por la API de Krill.
lang: es-ES
prev: admin-logs
next: null
tags:
- krill2
- módulo
- logger
- api
- reportes
---
# Logger | Reportes de API

**Reportes de API** lista las peticiones que recibe la API de Krill. Es especialmente útil cuando hay un CRM u otro sistema externo conectado: permite ver qué envió, qué respondió Krill y por qué falló una petición.

![Reportes de API](/img/krill2/logger/vue3/api-request-logs.png)

## La lista

Cada fila es una petición. Por defecto se muestran las de las **últimas 24 horas**, de la más reciente a la más antigua.

| Columna | Contenido |
| --- | --- |
| **Fecha petición** | Momento en que se recibió. |
| **Usuario** | Usuario que la hizo. Si no consta, se muestra *Servidor local*. |
| **Dirección remota** | IP de origen. Pulsarla la copia al portapapeles. |
| **Tiempo de respuesta** | Segundos que tardó Krill en responder. Sirve para detectar peticiones lentas. |
| **Código de estado** | Resultado HTTP con color: verde para 2xx, ámbar para 4xx, rojo para 5xx y gris para el resto (por ejemplo, redirecciones). |
| **Método** | `GET`, `POST`, `PUT`, `PATCH` o `DELETE`. |
| **Ruta** | Dirección de la API a la que se llamó, por ejemplo `/api/v2/isp/cpes/`. |
| **Equipo** | Servidor que atendió la petición. |
| **Vista** | La función de Krill que la procesó. |

Algunas de estas columnas pueden estar ocultas: el selector de columnas de la esquina derecha de la cabecera permite elegirlas. Cualquier columna ordenable se ordena pulsando su cabecera.

### Ver el detalle de una petición

La flecha del extremo izquierdo de cada fila despliega cuatro recuadros:

| Recuadro | Contenido |
| --- | --- |
| **Parámetros** | Los parámetros de la dirección (`?clave=valor`). |
| **Datos** | El cuerpo que envió quien llamó. |
| **Respuesta** | Lo que respondió Krill. |
| **Errores** | El error devuelto, resaltado en rojo, si lo hubo. |

Cada recuadro muestra los datos como una lista legible de campo y valor. **Ver sin formato** enseña el texto exacto y **Ver legible** vuelve a la lista. Un recuadro vacío indica **Sin datos**. Solo se puede desplegar una fila a la vez.

::: tip Investigar un error
Filtra por código de estado erróneo, despliega la petición y mira primero **Errores** y después **Datos**: lo habitual es que el sistema externo esté enviando un campo incorrecto.
:::

## Elegir el periodo

El botón del periodo (por defecto **Últimas 24 horas**) abre el cuadro **Seleccionar rango de fechas**, con la **Selección rápida** (de **Última hora** a **Últimos 30 días**) o un **Rango personalizado** con fecha y hora de inicio y de fin. Pulsa **Aceptar** para aplicarlo.

![Selector de rango de fechas](/img/krill2/logger/vue3/api-request-logs-tiempo.png)

## Filtrar

- **Buscador de la barra superior.** Admite filtros `clave:valor` para `data`, `errors`, `host`, `method`, `path`, `user`, `query_params`, `remote_addr`, `response`, `view`, `view_method`, `status_code` y las dos fechas límite. El icono de filtros junto al buscador abre un cuadro con un campo por filtro.

  ![Cuadro de filtros de Reportes de API](/img/krill2/logger/vue3/api-request-logs-filtros.png)

- **Filtros Avanzados** (icono de ajustes de la barra de la página). Abre un cuadro con **Usuario**, **Método** (*ALL*, `GET`, `POST`, `PUT`, `PATCH`, `DELETE`), **Ruta**, el tiempo de respuesta mínimo y el **Código de estado** (*ALL*, *OK* para respuestas 2xx o *ERROR* para 4xx y superiores). **Aceptar** aplica el filtro y **Restablecer filtros** lo quita. El periodo se conserva.

## Exportar a CSV

**Exportar esta página a CSV** descarga las filas de la página actual, con los filtros y el periodo aplicados, en un archivo `APIRequestLogs_<fecha>.csv`. Para exportar más filas, aumenta antes el número de filas por página. El icono de refrescar recarga los datos.
