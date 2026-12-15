---
title: ISP Customer | Clientes
description: Listado, alta y edición de clientes.
lang: es-ES
prev: /es/krill2/isp-customer/
next: cpes
tags:
- krill2
- módulo
- isp
- clientes
- realm
---
# ISP Customer | Clientes

Desde la vista principal de Customers se muestra el listado de éstos agrupados por Realm (puede haber uno o más Realms) y en él podemos hacer cambios masivos seleccionando varios a la vez.

Un **cliente** es la persona o entidad de la que cuelgan los CPEs. Para dar de alta un CPE tiene que existir antes el cliente al que asociarlo.

## La lista de clientes

![Lista de clientes](/img/krill2/isp-customer/vue3/customers.png)

Cada fila es un cliente. Las columnas visibles por defecto son acciones, ID, realm, nombre, ID externo, dirección, localidad y comentario. Con el selector de columnas se pueden añadir apellidos, ciudad, número de CPEs y las fechas de creación y actualización.

Pulsar el nombre abre la ficha del cliente.

Desde la cabecera de la lista se puede:

- **Añadir nuevo**: abre el formulario de alta.
- **Exportar a CSV**: descarga el resultado de la lista.
- **Eliminar seleccionados**: aparece al marcar una o varias filas.

La búsqueda es de texto libre.

::: danger Borrar un cliente
Al eliminar un cliente también se eliminan **todos sus CPEs y sus líneas POTS**. La confirmación lo recuerda y la acción no se puede deshacer.
:::

## Dar de alta un cliente

1. Pulsa **Añadir nuevo** en la cabecera de la lista.
2. Elige el **Realm** al que pertenecerá. Es obligatorio.
3. Rellena el **Nombre**, también obligatorio, y el resto de datos que conozcas.
4. Pulsa **Crear nuevo**.

![Alta de cliente](/img/krill2/isp-customer/vue3/customer-nuevo.png)

| Campo | Qué poner |
| --- | --- |
| **Nombre** y **Apellidos** | Nombre del cliente. Solo el nombre es obligatorio. |
| **ID externo** | El identificador del cliente en otro sistema, como el DNI/NIE o el ID del CRM o ERP. |
| **País**, **Ciudad**, **Localidad** y **Cód. Postal** | Ubicación del cliente. Ciudad y localidad se eligen de las que haya definidas. |
| **Dirección** | La dirección del cliente, no la de sus CPEs. |
| **Latitud** y **Longitud** | Coordenadas del cliente. Se rellenan solas al elegir una dirección propuesta. |
| **Comentarios** | Cualquier dato útil para contactar con el cliente, como un teléfono. |

Mientras escribes la dirección, la sección **Dirección del cliente** busca coincidencias y muestra un mapa con una lista de **Direcciones** propuestas:

- Si el cliente aún no tiene coordenadas, se elige automáticamente la primera propuesta.
- Pulsar otra propuesta, o pulsar directamente sobre el mapa, cambia la posición y rellena **Latitud** y **Longitud**.
- Si no hay coincidencias, el panel lo indica con el aviso «No se han encontrado resultados para la dirección introducida».

::: tip
Si la ficha se cierra con cambios sin guardar, la aplicación avisa antes de salir.
:::

## La ficha del cliente

![Ficha de cliente](/img/krill2/isp-customer/vue3/customer-detalle.png)

La ficha tiene dos pestañas:

- **Datos personales**: los campos del alta, el mapa y las direcciones propuestas. El botón **Actualizar** guarda los cambios.
- **CPEs**: los equipos del cliente. Desde aquí se pueden **eliminar seleccionados** o **asignar lat/long seleccionados** a varios CPEs a la vez. Pulsar un CPE abre su ficha.

El menú de tres puntos de la cabecera de la ficha permite eliminar el cliente.
