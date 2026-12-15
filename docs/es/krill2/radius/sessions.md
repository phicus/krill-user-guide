---
title: Radius | Sesiones
description: Consulta de sesiones PPPoE conectadas y duplicadas, filtros y desconexión de sesiones.
lang: es-ES
prev: index
next: history
tags:
- krill2
- módulo
- radius
- pppoe
- sesiones
- desconectar
---
# Radius | Sesiones

**Sesiones** muestra las sesiones RADIUS activas, es decir, los abonados que están conectados ahora mismo. Desde aquí se localiza a un abonado y se puede desconectar su sesión.

![Lista de sesiones](/img/krill2/radius/vue3/sessions.png)

## La lista de sesiones

Cada fila es una sesión. Las columnas son:

| Columna | Qué muestra |
| --- | --- |
| **CPE** | Nombre del CPE en Krill. Pulsarlo abre ese CPE en Monitoring. |
| **Usuario** | Usuario con el que se ha marcado la sesión. Pulsarlo abre el [Historial](/es/krill2/radius/history.html) con las sesiones cerradas de ese usuario. |
| **Identificador de Cliente** | Identificador del equipo, normalmente su MAC, con botón para copiarlo. |
| **NAS** | IP del NAS que atiende la sesión. |
| **IP enmascarada** | IP concedida a la sesión, con botón para copiarla. |
| **Inicio** | Fecha y hora en que empezó la sesión. |
| **Acciones** | El botón **Desconectar…** de la fila. |

El selector de columnas, en la esquina derecha de la cabecera de la tabla, permite mostrar u ocultar columnas. La tabla se ordena pulsando la cabecera de una columna y por defecto se ordena por usuario.

::: warning Fecha de inicio con aviso
Si la fecha de inicio de una sesión aparece en negrita con un triángulo de aviso (*La fecha del NAS probablemente es incorrecta*), el reloj del NAS va adelantado más de 5 minutos y la sesión figura como iniciada en el futuro. Conviene revisar la hora del NAS.
:::

## Vistas de sesiones

El botón de la barra de herramientas (por defecto **Sesiones Online**) cambia qué sesiones muestra la lista:

| Vista | Qué muestra |
| --- | --- |
| **Sesiones Online** | Las sesiones activas. Es la vista por defecto. |
| **Sesiones Duplicadas** | Sesiones repetidas por usuario. |
| **Direcciones IP Duplicadas** | Sesiones que comparten la misma IP. |
| **Identificador de Cliente** | Sesiones que comparten el mismo identificador de cliente. |

La vista elegida se guarda en la dirección de la página.

## Buscar y filtrar sesiones

Los filtros se aplican sobre la vista elegida. Hay dos formas de usarlos.

### Barra de búsqueda

El campo de búsqueda de la barra superior admite filtros con la forma `clave:valor`:

| Filtro | Qué busca |
| --- | --- |
| `username` | Usuario de la sesión |
| `framedipaddress` | IP asignada |
| `callingstationid` | Identificador del equipo (normalmente su MAC) |
| `krillcpename` | Nombre del CPE en Krill |
| `nasipaddress` | IP del NAS que atiende la sesión |

### Cuadro de filtros

El icono de filtros que hay junto a la barra de búsqueda abre un cuadro con un campo por cada filtro: usuario, dirección IP, identificador de cliente, CPE y NAS. **Búsqueda** aplica los valores y **Limpiar filtros** los borra.

![Cuadro de filtros de sesiones](/img/krill2/radius/vue3/sessions-filtros.png)

## Actualizar la lista

El indicador **Actualizado hace…** informa de cuándo se cargaron los datos. El botón de refresco recarga la lista y el menú del icono de refresco automático permite activar la recarga periódica (cada 30 segundos). Viene desactivada y se pausa mientras la pestaña del navegador no está visible.

## Desconectar sesiones

Desconectar una sesión corta la conexión del abonado: este pierde el servicio hasta que su equipo vuelva a conectarse.

### Desconectar una sesión

1. Localiza la sesión con la barra de búsqueda o los filtros.
2. Pulsa **Desconectar…** en la columna **Acciones** de la fila.
3. En el cuadro **¿Desconectar …?** revisa el aviso (*El abonado pierde la conexión hasta que su equipo vuelva a conectarse*).
4. Pulsa **Desconectar** para confirmar o **Cancelar** para dejarlo.

### Desconectar varias sesiones

1. Marca las casillas de las sesiones, o la de la cabecera para marcar todas las de la página.
2. Pulsa **Desconectar seleccionados…**, que aparece al seleccionar.
3. El cuadro de confirmación lista las sesiones afectadas. Pulsa **Desconectar**.

Al terminar, la aplicación muestra un único aviso con el resultado: *N sesiones desconectadas* o, si alguna ha fallado, *No se pudieron desconectar X de Y sesiones* seguido del motivo.

::: tip Qué pasa después
Las sesiones desconectadas salen de la vista **Sesiones Online** enseguida y desaparecen de la selección; las que han fallado se quedan seleccionadas para poder reintentarlo. Un segundo después la lista se recarga para reflejar el estado real, ya que el NAS tarda un momento en cerrar el registro de la sesión.
:::

::: warning Desconectar no bloquea al abonado
Desconectar solo cierra la sesión actual: el abonado pierde la conexión hasta que su equipo vuelva a conectarse, lo que puede ocurrir en cuanto este lo intente.
:::
