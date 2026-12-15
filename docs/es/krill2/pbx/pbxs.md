---
title: PBX | PBXs
description: Listado, alta, edición, elementos y esquema de las PBXs de los clientes.
lang: es-ES
prev: /es/krill2/pbx/
next: cdrs
tags:
- krill2
- módulo
- pbx
- ddis
- grupos
- colas
- recepcionistas
- horarios
- realm
---
# PBX | PBXs

Una **PBX** es la centralita virtual de un cliente. Esta pantalla lista las PBXs, permite crear una nueva para un cliente y abre su ficha de edición y su esquema.

## La lista de PBXs

![Lista de PBXs](/img/krill2/pbx/vue3/pbxs.png)

Cada fila es una PBX. Las columnas son:

| Columna | Qué muestra |
| --- | --- |
| **Acciones** | El lápiz abre la ficha de edición, el icono de esquema abre el [esquema de la PBX](#esquema-de-la-pbx) y la papelera la elimina. |
| **ID** | Identificador de la PBX. |
| **Realm** | El realm del cliente. Pulsarlo filtra la lista por ese realm. |
| **Cliente** | El cliente al que pertenece la PBX. Pulsar su nombre abre la ficha de edición. |
| **DDIs** | Cuántos DDIs tiene. Pulsarlo abre la ficha en la pestaña **DDIs**. |
| **Elementos** | Un contador por cada tipo de elemento: líneas POTS usadas como extensión, esas mismas líneas con buzón de voz, **Grupos**, **Colas** y **Recepcionistas**. Pulsar uno abre la ficha en su pestaña. Los tipos que no tienen elementos no se muestran. |
| **Contexto por defecto** | El contexto de llamada de la PBX. |
| **Idioma para las locuciones** | El idioma de las locuciones, con su código, por ejemplo *Español (es)*. |
| **DDI salida** | El DDI que se usa para las llamadas salientes. |
| **Tiempo de timbrado** | Los segundos que suena cada extensión. |

El selector **Realm** de la cabecera filtra la lista por realm, y el botón de actualizar de la cabecera recarga los datos. 

## Crear una PBX

Cada cliente tiene su propia PBX. El alta parte siempre de un cliente:

1. Pulsa **Añadir nueva PBX…** en la cabecera.
2. Elige el **Realm** y busca el **Cliente** en el desplegable (la búsqueda se lanza al escribir 3 o más caracteres).
3. Según el cliente, la ventana ofrece una de estas opciones:
    - Si **no tiene PBX**, aparece el botón **Añadir nueva PBX**. Al pulsarlo se crea la centralita y se abre su ficha de edición.
    - Si **ya tiene PBX**, aparece un selector **PBX** con las del cliente y el botón **Editar PBX**, que abre la ficha de la seleccionada.

La PBX nueva se crea con valores iniciales: el idioma *Español (es)*, el primer contexto disponible, todos los días festivos definidos en [Días festivos](/es/krill2/pbx/holidays.html) y un comentario `PBX of <cliente>`. Todo ello se puede cambiar después en la ficha.

::: tip Extensiones
Las extensiones de una PBX son las líneas POTS del cliente marcadas como **Ext. PBX** en su CPE. Si al elegir extensiones en un DDI, grupo o cola el desplegable aparece vacío, el aviso indica que hay que marcar las líneas POTS del cliente como Ext. PBX (con un CLI de hasta 8 dígitos) en su [CPE](/es/krill2/isp-customer/cpes.html#lineas-pots-del-cpe).
:::

## Eliminar PBXs

- La papelera de una fila elimina esa PBX, tras pedir confirmación (*¿Eliminar la PBX de …?*).
- Para eliminar varias, marca las casillas y pulsa **Eliminar seleccionados…**.

::: danger
Eliminar una PBX no se puede deshacer.
:::

Al terminar, un aviso indica cuántas PBXs se han eliminado y, si alguna ha fallado, cuántas y por qué.

## La ficha de la PBX

![Ficha de PBX](/img/krill2/pbx/vue3/pbx-detalle.png)

La cabecera muestra **Edición de PBX: #n** y el nombre del cliente. Sus botones son:

- El botón de actualizar, que recarga la PBX desde el servidor.
- El botón con el nombre del cliente, que abre su ficha en ISP.
- **Esquema de la PBX #n**, que abre el esquema.
- **Actualizar PBX**, que guarda los cambios de la configuración general y vuelve a la pantalla desde la que se abrió la ficha.
- **Borrar PBX**, que elimina la PBX tras pedir confirmación.

La ficha tiene dos pestañas: **Datos básicos** e **Historial**. Si hay cambios sin guardar, la aplicación pregunta antes de salir de la ficha.

::: warning Dos formas de guardar
Los campos de las secciones **Configuración principal**, **Entrantes** y **Salientes** se guardan con **Actualizar PBX**. Los **Elementos** (DDIs, grupos, colas, recepcionistas y horarios) se guardan aparte: cada uno con el botón de su propia ventana, y se aplican en el momento, sin esperar a **Actualizar PBX**.
:::

### Configuración principal

| Campo | Para qué sirve |
| --- | --- |
| **Tiempo de timbrado** | Segundos que suena cada extensión, de 1 a 90. |
| **Horario** | El horario que sigue la PBX, elegido entre los horarios definidos en la pestaña **Horarios**. La opción `----` deja la PBX sin horario. |
| **Idioma** | Idioma de las locuciones de la PBX. Se puede elegir entre español, inglés, francés, catalán, alemán, italiano y portugués. |
| **Contextos** | El contexto de llamada de la PBX, de la lista de [contextos](/es/krill2/pbx/contexts.html). |
| **Comentarios** | Texto libre. |
| **Vacaciones** | Los días festivos que aplican a esta PBX, como etiquetas. Se pueden elegir de la lista de [Días festivos](/es/krill2/pbx/holidays.html), quitar con la cruz de cada etiqueta o añadir con los dos botones de calendario: uno para un **día** y otro para un **rango de fechas**. |

Los festivos se guardan como `día/mes` (por ejemplo `25/12`), como rango (`1/8-15/8`) o como `$easter$` para el festivo móvil de Semana Santa. Si un día añadido a mano no es válido, el formulario avisa con *Fecha inválida. Formato: DD/MM*.

### Entrantes

Define a dónde va una llamada que entra en la PBX según el momento en que llega:

| Campo | Cuándo se aplica |
| --- | --- |
| **Fijo** | Destino fijo. |
| **Dentro del horario** | Llamadas que llegan dentro del horario de la PBX. |
| **Fuera del horario** | Llamadas que llegan fuera del horario. |
| **Vacaciones** | Llamadas que llegan en un día festivo de la PBX. |

Los cuatro campos son selectores de **destino**. Un destino puede ser **Nada** (sin destino: la llamada se cuelga) o un elemento de la PBX, que se muestra con su icono, su color y una etiqueta `tipo:descripción`: `pots` para una extensión, `vm` para un buzón de voz, `grp` para un grupo, `que` para una cola y `rec` para un recepcionista (por ejemplo `rec:Menu principal`). Los mismos selectores de destino aparecen en los DDIs, grupos, colas y recepcionistas.

### Salientes

- **DDI saliente**: el DDI de la PBX que se usa para las llamadas salientes. Solo se pueden elegir DDIs que ya existan en la pestaña **DDIs**.

### Elementos

Los elementos se organizan en cinco pestañas. En todas ellas funciona igual:

- El botón **Añadir nuevo …** de la esquina superior derecha (o el botón grande, si la pestaña está vacía) abre la ventana de alta.
- Cada elemento es una tarjeta. Pulsar la tarjeta o su lápiz abre la ventana de edición, y su papelera lo elimina.

::: warning Borrado inmediato
La papelera de las tarjetas de elementos borra el elemento al momento, sin pedir confirmación.
:::

#### DDIs

Un DDI es un número de entrada de la PBX. La tarjeta muestra el número, sus **Extensiones** y el destino de las llamadas **Entrantes**.

| Campo | Para qué sirve |
| --- | --- |
| **DDI** | El número. Es obligatorio: nueve cifras que empiezan por 6, 7, 8 o 9, con un prefijo internacional de dos cifras opcional (por ejemplo `+34` o `0034`). |
| **Extensiones** | Las extensiones que suenan cuando se llama a este DDI. |
| **Entrantes** | El destino de la llamada. |

Para crear uno, pulsa **Añadir nuevo DDI**, rellena los campos y confirma con el mismo botón. Para modificarlo, usa **Actualizar DDI**.

#### Grupos

Un grupo reúne extensiones que suenan a la vez.

| Campo | Para qué sirve |
| --- | --- |
| **Nombre** | Obligatorio, de al menos 3 caracteres. |
| **CLI** | El número interno del grupo: de 1 a 6 cifras, sin empezar por 0. No puede repetirse con el de otro grupo o cola de la PBX. |
| **Extensiones** | Las extensiones que forman el grupo. |
| **Fallo** | Destino para el caso de fallo (aparece como **Error** en el esquema). |
| **Fuera de horario** | Destino para las llamadas fuera del horario. |
| **Horario** | El horario del grupo, de la lista de horarios de la PBX. |
| **Vacaciones** | Interruptor del grupo. |
| **Monitor de reproducción** | Interruptor del grupo. |

Los botones de la ventana son **Añadir nuevo Grupo** y **Actualizar Grupo**.

#### Colas

Una cola atiende las llamadas con varias extensiones y mantiene al llamante en espera. Comparte con los grupos los campos **Nombre**, **CLI**, **Extensiones**, **Fallo**, **Fuera de horario**, **Horario**, **Vacaciones** y **Monitor de reproducción**, con las mismas reglas. La ventana está dividida en dos paneles desplegables:

- **General**: los campos anteriores.
- **Opciones**: **Tiempo de espera entre llamadas** (0 a 60 s), **Máximo de usuarios** (1 a 50), **Tiempo de espera para usuarios** (de 10 s a 20 min), **Tiempo de espera para agentes** (1 a 60), **Locución**, **Anunciar**, **Frecuencia de anuncio** y **Frecuencia de anuncio periódico** (0 a 60 s). En **Anunciar** se elige entre una lista de departamentos, como *Facturación*, *Servicios a cliente*, *Finanzas* o *Recursos humanos*.

Los botones son **Añadir nueva Cola** y **Actualizar Cola**.

#### Recepcionistas

Un recepcionista es un menú de voz. La tarjeta muestra su **Definición**: la lista numerada de opciones y el destino de cada una.

| Campo | Para qué sirve |
| --- | --- |
| **Nombre** | Obligatorio, de al menos 3 caracteres. |
| **Locución** | Obligatoria. Se elige un número de 0 a 99. |
| **Horario** | El horario del recepcionista. |
| **Fallo** y **Fuera de horario** | Destinos para esos casos. |
| **No repetir locución** | Interruptor del recepcionista. |

Las **Opciones** del menú solo se pueden añadir cuando el recepcionista ya existe:

1. Crea el recepcionista con **Añadir nuevo Recepcionista**. Al guardar, vuelve a abrirlo con el lápiz.
2. En la sección **Opciones**, rellena el **Nombre**, la tecla (**Dial**, de 0 a 19) y el destino (**Salto**) de la nueva opción y pulsa **Añadir una opción adicional**.
3. Las opciones existentes se modifican en su fila y se guardan con la marca de verificación; la papelera de la fila las elimina.
4. Los cambios de los campos generales se guardan con **Actualizar Recepcionista**.

#### Horarios

Un horario define cuándo se considera que la PBX está dentro del horario. Cada horario tiene un nombre y una o más franjas.

1. Pulsa **Añadir nuevo Horario**, escribe el **Nombre** (al menos 3 caracteres) y confirma con **Añadir nuevo Horario**. La ventana sigue abierta sobre el horario recién creado.
2. En **Definición del Horario**, pulsa **Añadir una opción adicional** para añadir una franja.
3. Para cada franja, indica:
    - la casilla de **activo** de la primera columna;
    - **Desde el día** y **Hasta el día**, de lunes a domingo;
    - la franja de mañana (**Mñn. de** y **Mñn. a**), obligatoria;
    - la franja de tarde (**Trd. de** y **Trd. a**), opcional. Los campos «a» se habilitan cuando se ha elegido el campo «de» correspondiente.
4. La papelera de la franja la quita. Guarda con **Actualizar Horario**.

La tarjeta del horario resume las franjas activas, por ejemplo `mon-fri: 09:00-14:00 / 16:00-19:00`. Para poder guardar, un horario existente necesita al menos una franja y todas deben tener los días y la franja de mañana completos.

### Historial

La pestaña **Historial** recoge las peticiones a la API hechas sobre esta PBX: fecha, usuario, dirección, host, método, ruta, vista, código de estado y tiempo de respuesta. Al desplegar una fila se ven los parámetros de la consulta, los datos enviados, la respuesta y los errores. El selector de fechas de la cabecera acota el periodo.

## Esquema de la PBX

![Esquema de PBX](/img/krill2/pbx/vue3/pbx-grafo.png)

El **esquema** es un diagrama de la PBX con sus DDIs, recepcionistas, grupos, colas, buzones de voz y extensiones, y los enlaces entre ellos: de cada DDI a su destino, y de cada elemento a sus destinos de **Error** y **Out of Schedule** (fuera de horario). Se abre desde el icono de esquema de la lista o con el botón **Esquema de la PBX** de la ficha.

- Los seis botones de la derecha de la cabecera muestran u ocultan cada tipo de nodo: **DDIs**, **Recepcionistas**, **Grupos**, **Colas**, **Buzones de voz** y **Extensiones**.
- La cabecera indica el **Cliente** y el botón **Editar PBX** vuelve a la ficha.
- El botón de actualizar recarga el diagrama.
