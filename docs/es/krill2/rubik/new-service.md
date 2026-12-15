---
title: Rubik | Nuevo servicio
description: Asistente de alta de servicios mayoristas en tres pasos, con los tres métodos de búsqueda de cobertura.
lang: es-ES
prev: /es/krill2/rubik/services
next: /es/krill2/rubik/trouble-tickets
tags:
- krill2
- módulo
- rubik
- mutualización
- mutualizado
- bitstream
- servicios
- cobertura
- alta
---
# Rubik | Nuevo servicio

**Servicios > Nuevo servicio** abre un asistente de tres pasos para dar de alta un servicio mayorista. El botón **Nuevo servicio** del panel de control, de la lista de servicios y del kanban abre el mismo asistente.

| Paso | Qué se hace |
| --- | --- |
| 1. **Cobertura** | Se busca la dirección y se comprueba que el owner puede dar servicio en ella. |
| 2. **Datos del cliente** | Se rellenan los datos del cliente y del servicio. |
| 3. **Resumen** | Se revisa todo y se crea el servicio. |

Los botones de la parte inferior son **Atrás**, **Cancelar**, **Siguiente** y, en el último paso, **Crear servicio**. No se puede avanzar de paso mientras el actual no esté completo, y las pestañas de los pasos 2 y 3 permanecen deshabilitadas hasta entonces.

::: tip Cancelar
**Cancelar** vuelve a la pantalla desde la que se abrió el asistente. Si ya hay una cobertura elegida o datos escritos, la aplicación pide confirmación antes de descartarlos.
:::

## Paso 1: Cobertura

La cobertura se puede buscar de tres maneras, que se eligen con las pestañas **Mapa**, **Dirección** y **Código**. La aplicación recuerda el método usado la última vez y también lo guarda en la URL (`?mode=map`, `?mode=address` o `?mode=code`).

En los tres métodos el recorrido es el mismo: se localiza la dirección, se elige la unidad concreta (el portal, la escalera, el piso o el producto) y se comprueba la cobertura. Cuando el owner confirma que hay cobertura, aparece la etiqueta **Cobertura confirmada con** seguido del nombre del owner y se habilita **Siguiente**. Si no la hay, un aviso indica **Esta dirección no tiene cobertura con** ese owner y no se puede continuar.

::: warning Cambiar de método
Cambiar de pestaña descarta la cobertura elegida hasta ese momento. Lo mismo ocurre al modificar cualquier campo de la búsqueda.
:::

### Por mapa

![Búsqueda de cobertura por mapa](/img/krill2/rubik/vue3/crear-mapa.png)

La pestaña **Mapa** muestra a la izquierda el buscador y a la derecha el mapa, con la **Latitud** y la **Longitud** del punto elegido. Al abrirla, si el navegador lo permite, el mapa se centra en tu ubicación; si no hay permiso, o la conexión no es segura, se centra en la sede de la empresa.

1. Localiza la dirección de una de estas formas:
    - Escribe en **Buscar una dirección** (a partir de tres caracteres se proponen resultados) y elige uno.
    - Pulsa en el mapa para elegir un punto: la aplicación propone la dirección correspondiente.
2. Aparece el bloque **Detalles de la dirección** con los datos propuestos. Revísalos y corrígelos si hace falta antes de buscar:

    | Campo | Notas |
    | --- | --- |
    | **Código postal** | Obligatorio y numérico. |
    | **Número** | Obligatorio y numérico. |
    | **Nombre de la vía** | Obligatorio. |
    | **Tipo de vía**, **Localidad**, **Ciudad**, **Provincia** y **País** | Opcionales. |

    El botón **Limpiar** vacía el formulario.
3. Pulsa **Buscar cobertura aquí**. Las direcciones encontradas se listan bajo el título **Direcciones** y se marcan en el mapa con el color de su owner. Si no hay ninguna, aparece **No se han encontrado resultados**.
4. Pulsa una dirección (en la lista o en el mapa). Se abre la lista de **Subdirecciones**, con una tarjeta por cada portal, escalera, piso o puerta disponible. Con la cruz se vuelve a la lista de direcciones; si el listado es largo se pagina.
5. En la tarjeta de la subdirección, pulsa **Verificar cobertura**. Si el owner trabaja con productos, el botón es **Ver productos** y despliega la lista de productos disponibles: al elegir uno se verifica la cobertura para él. Si la dirección no tiene subdirecciones, la aplicación indica **No se han encontrado subdirecciones para esta dirección**.

### Por dirección

![Búsqueda de cobertura por dirección](/img/krill2/rubik/vue3/crear-direccion.png)

La pestaña **Dirección** busca en la base de direcciones de los owners rellenando los datos postales. A la izquierda está el formulario y a la derecha la tabla de resultados.

1. Rellena al menos el **Código postal** o el **Nombre de la vía**. El formulario admite también **Localidad**, **Ciudad**, **Provincia**, **Tipo de vía** y **Número**.
2. Pulsa **Buscar**. El botón solo está activo si hay código postal o nombre de la vía.
3. La tabla muestra, por cada dirección, **Código postal**, **Localidad**, **Ciudad**, **Provincia**, **Tipo de vía**, **Nombre de la vía**, **Número** y **Origen** (el owner que la aporta; al pasar el ratón se ve el **ID de dirección**). Pulsa una fila para elegir la dirección.
4. Aparece el listado de **Subdirecciones**, con una tarjeta por portal, escalera, piso o puerta y la etiqueta del owner. Cada tarjeta tiene un botón con el producto del owner; al pulsarlo se verifica la cobertura. Si el owner trabaja con productos, el botón es **Ver productos** y despliega la lista para elegir uno. El listado admite **Subdirecciones por página** (12, 24, 48 o todas) y paginación.

::: tip Ayuda al rellenar
Los desplegables de **Localidad**, **Ciudad**, **Provincia**, **Nombre de la vía** y **Tipo de vía** proponen los valores que existen y se rellenan solos cuando solo hay una opción. Al escribir un código postal completo (cinco caracteres o más), la tabla ya muestra sus direcciones sin pulsar **Buscar**. El icono de la papelera vacía el formulario y los resultados.
:::

::: warning Número de la calle
La dirección elegida debe tener un número de calle numérico. Si no lo tiene, la aplicación avisa con **El número de calle debe ser numérico** y no carga las subdirecciones.
:::

### Por código IUA o GESCAL

![Búsqueda de cobertura por código](/img/krill2/rubik/vue3/crear-codigo.png)

La pestaña **Código** sirve cuando ya se conoce el identificador de la dirección en el owner.

1. Escribe el código en **Código IUA / GESCAL**.
2. Pulsa **Buscar** o **Intro**.
3. Aparece una tarjeta por cada owner y producto que reconoce el código, con la etiqueta del owner y el código. Pulsa el botón con el nombre del producto para verificar la cobertura.

Si el código no devuelve nada, la aplicación indica **No se han encontrado resultados**. La cruz del campo borra el código y los resultados.

## Paso 2: Datos del cliente

Con la cobertura confirmada, **Siguiente** abre el formulario del servicio. Los campos los define cada owner, así que pueden variar. Lo habitual es:

| Campo | Notas |
| --- | --- |
| **Owner**, **Producto** y **UID de dirección** | Vienen de la cobertura y no se pueden editar. |
| **Perfil de servicio** | Se elige entre los perfiles que ofrece el owner para esa dirección. |
| **PPAI** | Punto de interconexión. Si la cobertura solo ofrece uno, se rellena solo y no se puede cambiar; si ofrece varios, hay que elegir. |
| Datos del cliente | Nombre del cliente, **ID externo**, **Teléfono**, comentarios y otros datos que pida el owner. |
| **ID remoto** | Identificador remoto del servicio, según las especificaciones del owner. |

Sobre el formulario aparecen los **UIDs** de la cobertura como etiquetas. **Siguiente** se habilita cuando el formulario es válido.

::: tip Volver atrás
Si desde el paso 2 vuelves al paso 1 y eliges otra cobertura, los datos del cliente ya escritos se conservan, salvo los que dependen de la cobertura. Si el nuevo owner tiene un formulario distinto, se descartan los datos para los que no tiene campo.
:::

## Paso 3: Resumen

El resumen lista todos los datos que se van a enviar. Revísalos y pulsa **Crear servicio**; mientras se envía, el botón muestra **Creando...**. Si todo va bien, aparece **Servicio creado correctamente** y se abre la ficha del nuevo servicio, que a partir de ahí pasa por los estados que tenga el owner en su procedimiento. Si falla, se muestra **Se ha producido un error al crear el servicio** con el detalle, y los datos se conservan para corregirlos.

## Crear un ticket si algo falla

Si algún owner admite tickets de incidencia, la barra del asistente muestra el botón **Crear ticket de incidencia**. Abre el [formulario de ticket](/es/krill2/rubik/trouble-tickets.html#crear-un-ticket) con el owner ya elegido (si la cobertura es de un owner que admite tickets) y, con los botones **Agregar información a los comentarios**, permite pegar en el comentario la **Dirección**, la **Subdirección**, los **Códigos UIDs** y el **Último mensaje de error** del asistente.
