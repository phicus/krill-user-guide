---
title: Cuadro de mandos
description: Vista inicial de Krill.
lang: es-ES

prev: users
next: null
tags:
- krill2
- cuadro de mandos
- meta-buscador
- widgets
- menú de usuario
- usuario
- logout
---
# Cuadro de mandos

Cuando el usuario entra en la interfaz web se muestra el cuadro de mandos del módulo activo (por defecto, **Monitoring**):

![Dashboard](/img/krill2/main/vue3/dashboard.png)

Aquí también encontramos los elementos que nos acompañarán en el resto de páginas de Krill2:

- [Barra de herramientas y búsqueda local](#barra-de-herramientas-y-busqueda-local)
- [Menú de usuario](#menu-de-usuario)
- [Menú lateral y Meta buscador](#menu-lateral-y-meta-buscador)

La página de inicio de KrillUI se puede personalizar con varios widgets, que permiten ver el estado general de la red, las incidencias más críticas de hosts y servicios, el estado de salud del sistema de monitorización, etc.

En la cabecera del cuadro de mandos se ve el estado de la versión de monitorización, cuándo se actualizó por última vez la información, el selector de **impacto de negocio mínimo** (filtra los problemas por su impacto) y el botón **Refresh** para recargar los datos.

## Personalizar el dashboard

Pulsa el icono de los 3 puntos de la cabecera para abrir el menú:

![Menú de los tres puntos](/img/krill2/main/vue3/menu-tres-puntos.png)

- **Customize dashboard**: activa el modo edición.
- **Reset to default**: devuelve el dashboard a su configuración por defecto.

En el modo edición cada widget se rodea de un borde discontinuo:

![Modo edición](/img/krill2/main/vue3/modo-edicion.png)

- Arrastra el widget desde el icono de la esquina superior derecha, o usa las flechas arriba y abajo, para moverlo.
- El icono de las flechas horizontales cambia su ancho.
- El botón rojo **−** de la esquina superior izquierda lo elimina.
- **Reset to default** restaura la configuración por defecto y **Done** guarda los cambios y sale del modo edición.

## Widgets

Los widgets que se muestran por defecto son:

- **Network Summary** (Resumen de la red): gráficas coloreadas con el estado de la red, separando hosts y servicios y sus estados.
- **Host Problems**: problemas de hosts con mayor afectación, ordenados por criticidad.
- **Service Problems**: problemas de servicios con mayor afectación, ordenados por criticidad.
- **History Problems (Last 24h)**: problemas registrados por Krill en las últimas 24 horas.
- **Last Notifications**: las últimas notificaciones recibidas.

Cada lista tiene un enlace **View all** que abre la vista completa.

## Barra de herramientas y búsqueda local

![Barra de herramientas](/img/krill2/main/vue3/barra-herramientas.png)

La barra superior contiene, de izquierda a derecha: el botón que muestra u oculta el menú lateral, el módulo activo, el buscador local, los accesos a las búsquedas guardadas, el desplegable **Views** y el menú de usuario.

El buscador permite realizar búsquedas en la vista local, si ésta lo permite, o en la vista principal del módulo activo. Por ejemplo, si estamos en la ficha de un CPE y realizamos una búsqueda, nos mostrará el listado de equipos y servicios que coincidan con los criterios.

Al hacer clic en el buscador se sugieren filtros (`alarm:`, `problem:`, `critical:`, `down:`...) que se pueden combinar con texto libre:

![Sugerencias del buscador](/img/krill2/main/vue3/buscador-sugerencias.png)

::: tip
Con la estrella que hay junto al buscador se guarda la búsqueda actual como favorita. El icono de marcador abre un menú con los **marcadores guardados** y las **búsquedas recientes** de esa vista, para acceder a ellos más rápido.

![Marcadores y búsquedas recientes](/img/krill2/main/vue3/busquedas-guardadas.png)
:::

### Vistas

El desplegable **Views** da acceso directo a las vistas del módulo: **All resources**, **WorldMap**, **Matrix** y **Smart Tree**.

![Vistas](/img/krill2/main/vue3/vistas.png)

## Menú de usuario

Pulsa el avatar de la esquina superior derecha. Muestra en primer lugar con qué usuario estamos logueados y, justo debajo, las aplicaciones/módulos de Krill. Dependiendo de los permisos del usuario se verá un módulo u otro, o todos.

![Menú de usuario](/img/krill2/main/vue3/menu-usuario.png)

Los módulos disponibles a día de hoy son:

- **Monitoring**: [Monitorización de equipos y servicios de la red](/es/krill2/monitoring/)
- **Rubik**: [Herramienta de gestión de redes mutualizadas con terceros](/es/krill2/rubik/)
- **Customer**: [Gestión de clientes y CPEs](/es/krill2/isp-customer/)
- **PBX**: [Gestión de PBX](/es/krill2/pbx/)
- **Radius**: [Control de sesiones PPPoE y Pool de IPs](/es/krill2/radius/)
- **Installer Tools**: [Herramientas del instalador](/es/krill2/installer-tools/)
- **Reporting**: informes
- **Logger**: [Reporte de logs de la API y del panel de administración](/es/krill2/logger/)
- **Admin**: [Administración e inventario de red pasiva (NAP/CTO)](/es/krill2/admin/)

Desde este menú también podemos cambiar el idioma (**English** / **Español**), consultar la información de la versión (**About Krill UI**) y cerrar la sesión (**Close session**).

## Menú lateral y Meta buscador

El menú del panel lateral incluye una serie de accesos directos a vistas o fichas de interés.

En la parte más alta está el Metabuscador (**Search in Krill...**).

![Metabuscador](/img/krill2/main/vue3/metabuscador.png)

El meta buscador es capaz de relacionar servicios y hosts en la misma búsqueda, haciendo posible encontrar un CPE buscando cualquier cosa relacionada con él, ya sea un dato administrativo o técnico.

A continuación están las entradas que cambian según el módulo que usemos.

![Menú lateral](/img/krill2/main/vue3/menu-lateral.png)

En el módulo de monitorización, por ejemplo, da acceso rápido a **Home**, a los recursos (**All resources**, con sus **Alarms** y **Problems**), a los grupos de hosts, a **Sonar**, a las ONUs sin provisionar, al estado de los PONs, al mapa (**WorldMap**), a **Matrix**, **Smart Tree**, la tabla CWMP, el histórico y los eventos de host.

El botón de la esquina superior izquierda de la barra muestra u oculta este menú.
