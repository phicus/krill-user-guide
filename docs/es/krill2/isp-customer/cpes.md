---
title: ISP Customer | CPEs
description: Listado, alta, edición y búsqueda de CPEs.
lang: es-ES
prev: customers
next: potses
tags:
- krill2
- módulo
- isp
- cpes
- realm
---
# ISP Customer | CPEs

El **CPE** es el equipo que se instala en casa del cliente para darle servicio. Según la tecnología recibe un nombre distinto:

- **GPON**: ONT
- **WiMAX**: antena o router
- **DOCSIS**: cable módem
- **G.HN**: router

## La lista de CPEs

![Lista de CPEs](/img/krill2/isp-customer/vue3/cpes.png)

Cada fila es un CPE. Se pueden mostrar muchas columnas: nombre, modelo, número de serie, MAC, cliente, dirección del cliente, estado, perfiles (velocidad, línea, TV, dirección y VoIP), IP fija, bridge, POTS, topología, notas y fechas de creación y actualización. El selector de columnas, en la esquina derecha de la cabecera de la tabla, permite elegir cuáles ver y la elección se recuerda.

- Pulsar el **nombre del CPE** abre su ficha. El lápiz de la columna **Acciones** hace lo mismo y la papelera lo elimina.
- La columna **Estado** muestra con iconos si el CPE está activo, si tiene acceso a Internet, si registra las líneas VoIP en un servidor externo, si es una sonda y si tiene las notificaciones habilitadas. Pulsar uno de ellos lo cambia, tras pedir confirmación.
- El botón **Exportar a CSV** descarga el resultado de la lista.

### Buscar CPEs

El campo de búsqueda de la barra superior admite texto libre y filtros con la forma `clave:valor`. Al empezar a escribir una clave, sugiere sus valores.

| Filtro | Qué busca | Ejemplo |
| --- | --- | --- |
| `cpename` | Nombre del CPE, completo | `cpename:vld0001` |
| `mac` | MAC, completa | `mac:02:00:00:00:00:01` |
| `sn` | Número de serie, completo | `sn:0123456789AB` |
| `external_id` | ID externo | `external_id:ERP-VLD-000001` |
| `customer` | Identificador numérico del cliente | `customer:42` |

::: warning Coincidencia exacta
Las búsquedas por `cpename`, `mac` y `sn` son exactas: hay que escribir el valor completo y confirmar con **Intro**. El filtro `customer` solo acepta el número del cliente, no su nombre.
:::

Si escribes algo con forma de MAC, el campo sugiere el filtro `mac` automáticamente.

El icono de filtros que hay junto al campo abre un cuadro con un campo por cada filtro (CPE, MAC, número de serie, ID externo y cliente), con los botones **Resetear filtros** y **Búsqueda**.

![Cuadro de filtros de CPEs](/img/krill2/isp-customer/vue3/cpes-filtros.png)

## Dar de alta un CPE

Hay dos caminos desde el botón **Añadir nuevo CPE**.

### Creación rápida

La flecha que acompaña al botón abre el menú **Creación rápida**, un cuadro con solo lo mínimo:

1. **Cliente**: el cliente al que pertenece el equipo.
2. **Tecnología** y **Modelos de CPE**.
3. **Número de serie** para modelos GPON (12 o 16 caracteres, solo letras y dígitos) o **MAC** para el resto (12 o 17 caracteres, hexadecimal con `:` opcional).
4. **Perfil de dirección**.
5. Pulsa **Añadir nuevo CPE**.

El resto de campos se completa después desde la ficha del CPE.

### Formulario completo

**Añadir nuevo CPE** abre la ficha vacía:

![Alta de CPE](/img/krill2/isp-customer/vue3/cpe-nuevo.png)

1. Elige el **Realm** y busca el **Cliente** en el desplegable. Si todavía no existe, **Nuevo cliente** permite crearlo sin salir del formulario.
2. Elige la **Tecnología** y el **Modelo**.
3. Rellena el identificador del equipo (número de serie o MAC, según el modelo) y los perfiles.
4. Pulsa **Crear**.

El cliente y el modelo son obligatorios. Al crear, se abre la ficha de edición del CPE.

## La ficha del CPE

![Ficha de CPE](/img/krill2/isp-customer/vue3/cpe-detalle.png)

En la cabecera aparecen el nombre del CPE, el cliente (un botón que abre su ficha) y los botones **Monitorizar**, que abre el CPE en Monitoring, y **Actualizar**, que guarda los cambios. La pestaña **Historial** recoge los cambios hechos sobre el CPE.

La pestaña **Datos básicos** se organiza en secciones:

### Datos básicos

| Campo | Para qué sirve |
| --- | --- |
| **Tecnología** y **Modelos de CPE** | Tecnología y modelo del equipo, agrupados por fabricante. |
| **Número de serie** | GPON: el serial del equipo (GPON-SerialNumber). Es lo que sincroniza el terminal con la OLT. |
| **DSN** | En ZTE, el número de serie precedido de `ZTE`, que relaciona la ONT con TR-069. |
| **MAC**, **MTA/ATA MAC** y **Wan MAC** | Direcciones del equipo. Para WiMAX, DOCSIS y G.HN la MAC identifica al CPE y le permite recibir IP. |
| **ID remoto** | Identificador remoto del CPE. Máximo 30 caracteres. |
| **Bridge** | Pone el equipo en modo puente. |
| **No reprovisionar** | Evita que Krill vuelva a provisionar el equipo. |
| **No reconfigurar** | Deshabilita los cambios de configuración por TR-069. |
| **Fecha de expiración** | Fecha en la que Krill cortará automáticamente el acceso a Internet del CPE. |

### Perfiles

| Campo | Para qué sirve |
| --- | --- |
| **Perfil de velocidad** | La tarifa, definida antes en la OLT y en [Perfiles de CPE](/es/krill2/isp-customer/cpe-profiles.html). |
| **Perfil de línea** | El mapa de VLANs que se usa al provisionar la ONT. |
| **Perfil de TV** | Activa o desactiva la TV en el servicio. |
| **Perfil de VoIP** y **Perfil de WiFi** | Plantillas de telefonía y de WiFi. |
| **Perfil de dirección** | Cómo se asigna la IP: *Pública* (rango público), *NAT* (rango NATeado) o *Fixed* (Krill reserva la IP fija del CPE y no la reparte por DHCP). |

### IP, PPPoE y WiFi

- **IP**: la **Dirección IP Fija** que se reserva para el CPE, la **Máscara de IP fija para asignar en el lado LAN** y la **Metro ethernet VLAN** si el servicio es Metro Ethernet.
- **PPPoE**: **Usuario** y **Contraseña**, si la conexión funciona por PPPoE y no por DHCP.
- **WiFi**: **SSID** y **Contraseña** de la red inalámbrica.

### Ajustes

| Opción | Efecto |
| --- | --- |
| **Activo** | Con la casilla marcada, el CPE está dado de alta en el servicio. |
| **Acceso a internet** | Con la casilla marcada, el equipo obtiene IP de navegación. |
| **Es una sonda** | Marca el equipo como sonda. |
| **Notificaciones habilitadas** | Krill avisa en el chat de cualquier evento del CPE. |
| **Debe registrar líneas VoIP en un servidor externo** | Indica que los teléfonos se registran en un servidor distinto al de Krill. |

### Información administrativa y mapa

Los datos de topología y localización del equipo:

- **Topología**: el CTO al que está conectado o cualquier dato de planta externa. En GPON, con la sintaxis propia para identificar las fibras.
- **ID Externo**: identificador del equipo en otro sistema.
- **País**, **Ciudad**, **Localidad**, **Código Postal** y **Dirección** del equipo instalado.
- **Latitud** y **Longitud**. El mapa propone direcciones y permite fijar la posición pulsando sobre él, igual que en la ficha del cliente.
- **Notas**: comentarios que no afectan a la provisión ni a la configuración.

### Líneas POTS del CPE

Si el equipo tiene puertos de telefonía, sus líneas se editan en la propia ficha:

| Campo | Para qué sirve |
| --- | --- |
| **CLI** | Número de teléfono de la línea (hasta 16 caracteres). Si dos líneas tienen el mismo CLI, el formulario avisa. |
| **Etiqueta** | Nombre o identificador de la línea (hasta 30 caracteres). |
| **Contexto** | El [contexto de llamada](/es/krill2/isp-customer/contexts.html). |
| **Idioma** | Idioma del contestador y de las opciones de centralita. |
| **DTMF** | Modo DTMF del teléfono. |
| **Usuario SIP** y **Contraseña SIP** | Necesarios solo si se registra en un servidor externo. Opcionales si se registra en la PBX de Krill. |
| **Ext. PBX** | Marca la línea como extensión de la PBX virtual. |
| **Contraseña Buzón** | Contraseña del buzón de voz (hasta 8 caracteres). |

## Acciones sobre varios CPEs

Al marcar las casillas de varias filas aparecen las acciones en bloque:

- **Eliminar seleccionados**: borra los CPEs y también sus líneas POTS. No se puede deshacer.
- **Asignar lat/long seleccionados**: fija las mismas coordenadas a todos.
- **Asignar perfil de dirección**: aplica un perfil de dirección a todos, tras pedir confirmación.

Al terminar, la aplicación muestra un único aviso con cuántos se han procesado y cuántos han fallado.
