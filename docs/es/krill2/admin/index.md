---
title: Esquemas (Admin)
description: Formularios de administración generados a partir del esquema de la API.
lang: es-ES
prev: null
next: null
tags:
- krill2
- módulo
- admin
- esquemas
- api
---
# Esquemas (Admin)

**Esquemas** (en inglés, **Schemas**; la aplicación se abre en `/schemas` y se conoce también como **Admin**) es la aplicación de administración genérica de Krill. Sus pantallas no están escritas una a una: se generan solas a partir del esquema de la API. Cada recurso administrable del backend tiene:

- una **lista**,
- un formulario de **alta** y
- un formulario de **edición**,

y los tres tienen la misma forma en todos los recursos. Lo que se aprende con uno vale para los demás.

::: tip Qué recursos aparecen
La aplicación muestra solo las operaciones que el backend etiqueta como `admin` en su esquema OpenAPI. Por eso el contenido del menú depende de tu instalación: si el backend añade o quita un recurso, aparece o desaparece sin tocar la interfaz. Los nombres de los recursos y de los campos (por ejemplo, NAPs, OLTs, leases IPv4 o logs) son los que define la API.
:::

## Inicio

![Inicio de Esquemas](/img/krill2/admin/vue3/home.png)

La pantalla **Esquemas · Administración** resume lo que ofrece la API y da acceso directo a cada recurso.

- **Contadores superiores**: **Recursos**, **Operaciones admin** y **Última actualización** (la hora a la que se cargó el esquema).
- **Atajos**: una tarjeta por operación, agrupadas por etiqueta (en la captura, *Admin*, *Dcim*, *Gis*, *Iplease*...). Cada tarjeta indica con una marca el tipo de operación (**GET** para listas, **POST** para altas, **DELETE** para borrados) y lleva a su pantalla al pulsarla.
- **Refrescar esquema**: vuelve a leer el esquema de la API. Úsalo si el backend ha cambiado y no ves un recurso nuevo.

Si la API no tiene ninguna operación admin, la pantalla lo indica con el aviso **No hay operaciones admin disponibles** y el botón **Refrescar esquema**.

::: tip Teclado
En el inicio se puede navegar por las tarjetas sin ratón: las flechas mueven la selección, **Intro** abre la tarjeta seleccionada y **Escape** quita la selección.
:::

### Menú lateral

El menú lateral repite las mismas operaciones. Empieza por **Inicio** y sigue con los recursos, agrupados bajo un encabezado por etiqueta. Las entradas de lista (por ejemplo, *List of NAPs*) abren la lista del recurso y las de alta (por ejemplo, *Create a NAP*) abren directamente el formulario de creación.

## Listas

![Lista de leases IPv4](/img/krill2/admin/vue3/lista-leases.png)

Una lista muestra los registros de un recurso en una tabla. La barra superior de la lista tiene el título del recurso, su descripción, el botón de **refrescar** y, si el recurso permite crear registros, el botón **Nuevo**.

- **Columnas.** Se generan a partir del esquema del recurso, así que cada lista tiene las suyas. Las fechas se muestran como `AAAA-MM-DD HH:MM:SS`. El selector de columnas de la esquina de la tabla permite mostrar u ocultar columnas, y la elección se recuerda por separado para cada recurso.
- **Orden y paginación.** El orden y la paginación los hace el servidor. Abajo se elige el número de filas por página (**Elementos por página**, 25 por defecto) y se navega entre páginas; el contador indica el rango y el total, por ejemplo *1-25 of 20000*.
- **Búsqueda.** El campo **Buscar** de la barra superior de la aplicación filtra la lista que tienes abierta. **Solo funciona en las listas**: en el inicio y en los formularios no hace nada.
- **Filtros en la URL.** La búsqueda, la página, el número de filas y el orden se guardan en la dirección de la página. Copiarla comparte el mismo resultado con un compañero, y al volver atrás desde una ficha recuperas la lista tal como la dejaste.
- **Abrir un registro.** Pulsar una fila abre su ficha (ver [Editar un registro](#editar-un-registro)).
- **Acciones.** La columna **Acciones** tiene un menú de tres puntos con lo que se puede hacer sobre ese registro (ver [Acciones de un registro](#acciones-de-un-registro)). Si el registro no ofrece ninguna, el botón aparece desactivado.

![Lista de logs](/img/krill2/admin/vue3/lista-logs.png)

Otros estados que puede mostrar la lista:

| Situación | Qué se ve |
| --- | --- |
| El recurso no tiene registros | **Aún no hay elementos**, con el botón **Crear el primero** si el recurso permite altas. |
| Falla la carga de datos | **Error al cargar los elementos** y el botón **Reintentar**. |

::: tip Listas de solo lectura
Algunos recursos, como los logs o los leases, solo se consultan: su lista no tiene botón **Nuevo** y los registros no se pueden modificar.
:::

## Crear un registro

![Formulario de alta de una OLT](/img/krill2/admin/vue3/crear-olt.png)

1. Pulsa **Nuevo** en la lista del recurso, o abre la entrada de alta desde el menú lateral o desde el inicio.
2. Rellena el formulario. Sus campos salen del esquema de la API: cada recurso tiene los suyos, y los obligatorios se marcan en rojo con el texto *required information* hasta que se rellenan. Los campos con valor por defecto aparecen ya rellenos (en la captura, **Snmp Community** con `public`).
3. Pulsa **Crear**. El botón permanece desactivado mientras falte algún dato obligatorio o haya un valor no válido.

Al terminar, un aviso confirma **El objeto se ha creado correctamente** y vuelves a la pantalla desde la que abriste el formulario (o, si lo abriste directamente, a la lista del recurso). Si el servidor rechaza los datos, se muestra **Ocurrió un error al crear el objeto** y el formulario se conserva para corregirlo.

Los otros dos botones:

- **Resetear** devuelve el formulario a su estado inicial.
- **Cancelar** descarta lo escrito y sale sin preguntar.

::: warning Cambios sin guardar
Si sales del formulario por otro camino (menú lateral, botón Atrás del navegador) con datos escritos, la aplicación pregunta **Tienes cambios sin guardar. ¿Descartarlos?**
:::

### Campos de ubicación

Los recursos con coordenadas (por ejemplo, un NAP o una localización) muestran un selector de **Ubicación** con los campos **Dirección**, **Latitud** y **Longitud**. Puedes buscar una dirección y elegirla en los resultados, escribir las coordenadas a mano (la latitud debe estar entre -90 y 90 y la longitud entre -180 y 180) o pulsar **Usar mi ubicación** para que el navegador detecte la tuya.

## Editar un registro

1. En la lista, pulsa la fila del registro.
2. La ficha muestra el nombre del recurso, el identificador del registro (por ejemplo, `#42`) y el mismo formulario que el de alta, relleno con los datos actuales.
3. Modifica lo que necesites. Mientras haya cambios aparece la marca **Cambios sin guardar**.
4. Pulsa **Guardar**. Solo se activa cuando hay cambios y todos los datos son válidos.

Al guardar, el aviso **El objeto se ha actualizado correctamente** confirma el cambio y vuelves a la lista de origen, con su página y filtros. Los botones **Descartar cambios** (restaura los valores originales) y **Cancelar** (sale sin preguntar) funcionan como en el alta. Si el servidor rechaza el cambio, aparece **Ocurrió un error al actualizar el objeto**.

Si no se encuentra el registro, la pantalla muestra **No se ha podido encontrar el elemento solicitado**.

::: tip Recursos que no se pueden editar
Si el recurso no ofrece una operación de modificación, la ficha es de solo lectura: muestra todos los campos del registro en tarjetas, sin botones de guardado. Las acciones que el registro permita (por ejemplo, eliminarlo) están en el menú de la cabecera de la ficha.
:::

## Acciones de un registro

El menú de tres puntos de la columna **Acciones** (y el de la cabecera de una ficha de solo lectura) ofrece las operaciones que la API declara para ese registro concreto, por lo que varían según el recurso y el registro. Se comportan de tres maneras:

- **Eliminar.** Pide confirmación (**¿Estás seguro de que quieres eliminar este objeto?**) y no se puede deshacer.
- **Acciones con datos.** Abren un cuadro con un pequeño formulario; se rellena y se pulsa **Enviar**. Las acciones que solo devuelven información la muestran en el cuadro en modo lectura.
- **Enlaces.** Abren otra pantalla o una dirección externa.

Cuando una acción termina bien se muestra **Acción realizada correctamente** y la lista se actualiza; si falla, **La acción ha fallado**.
