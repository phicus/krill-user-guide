---
title: Monitoring | Ficha del Host
description: Ficha técnica del Host
lang: es-ES
prev: history
next: cpe
tags:
- krill2
- módulo
- monitoring
- host
- services
---
# Monitoring | Ficha del Host

[[toc]]

La ficha es el elemento principal de la monitorización de los hosts de Krill. Se genera para cada equipo de red o servidor (para los CPE hay una ficha específica) y se abre desde cualquier lista.

Reúne la información obtenida por los servicios de Krill, en tiempo real y con el histórico de aquellos de los que se guarda registro.

![MonitoringHost](/img/krill2/monitoring/vue3/host-overview.png)

Una barra de pestañas da acceso a cada aspecto del host. En el caso de las pestañas que no tienen contenido para ese host se ocultan o se desactivan. En la cabecera se ve el nombre, el tipo de equipo y su estado, y a la derecha:

- La valoración de **impacto de negocio** que se muestra usando iconos de estrellas.
- El conmutador de **actualización automática**: la página se refresca sola periódicamente y se puede desactivar desde aquí.
- El menú **Acciones**.

## Acciones

Desde el desplegable **Acciones** se hacen las acciones sobre ese equipo:

- **Volver a comprobar**: comprueba el estado del host y sus servicios en ese momento.
- **Reconocer**: *reconoce* el problema, marcándolo como visto para que deje de contar como pendiente.
- **Programe un tiempo de inactividad**: programa una *parada*, un periodo en el que el host no se vigila a efectos de alarma.

Según el tipo de equipo se añaden otras, como reiniciar, provisionar/desprovisionar o reconfigurar.

## Monitor del host

Es la pestaña inicial (*Monitor OLT* en la imagen; *Monitor CPE* en un CPE). Se organiza en bloques; solo aparecen los que aplican a ese tipo de host.

**Datos técnicos.** Modelo, ubicación y los identificadores del equipo que tenga definidos: *Remote ID*, *DSN*, MAC, MAC de WAN, MAC de MTA y usuario PPPoE. En el número de serie hay un botón para alternar entre hexadecimal y ASCII. Si el host tiene información adicional, se muestra aquí.

**Registros** (solo en CPEs). Dónde está registrado el equipo: la OLT, el PON y el ID de la ONU, junto con el estado de registro, las etiquetas, la fecha de caducidad y el tiempo de actividad.
- El menú junto a la OLT enlaza a su ficha, a Matrix, al Smart Tree de esa OLT y al estado del PON.
- Pulsar el PON abre directamente el estado de sus ONUs.
- Pulsar un estado de registro abre el listado de *All* de los hosts con ese mismo estado.

**IPs.** Todas las direcciones del equipo, cada una con su tipo y su origen (por ejemplo, DHCP o CWMP). Desde el menú de cada IP se puede abrirla en otra pestaña o copiarla.

**Teléfonos** (solo en CPEs). Los puertos POTS con su número, si tienen extensión de PBX y si tienen buzón de voz. Un botón abre las llamadas de ese teléfono en la tabla de CDRs.

**Línea de tiempo de LiveStatus.** Una línea de tiempo con el estado de cada servicio y su último mensaje de salida, junto a los eventos más importantes (IPs, provisión…). Se puede filtrar por servicio, cambiar el rango de fechas y activar el zoom. Dos botones abren la **Tabla de registros** (cambios de estado, con buscador) y la **Tabla de eventos** (con sus datos).

**Gráficos en tiempo real.** Ancho de banda, Tx/Rx y QoS, cuando el equipo ofrece esas métricas.

Para la lista de servicios habituales de cada tecnología consulta la ficha del CPE.

## Servicios

Detalle de los servicios del host. A la izquierda, la lista con su estado y un buscador; a la derecha, el servicio elegido con tres pestañas:

![MonitoringHostServices](/img/krill2/monitoring/vue3/service-overview.png)

- **Información**: desde cuándo está en ese estado, la salida del último check, cuándo fue el último y el próximo, el comando de check, su duración, el intervalo y los intentos máximos, y las métricas (*Performance Data*) cuando las hay. Desde aquí se puede **reconocer** el servicio, **programar una parada** o **relanzar el check**.
- **Gráficas**: gráficas de las métricas del servicio.
- **Historial**: cambios de estado del servicio.

## Gráficas

Gráfica del ancho de banda y de cualquier otra métrica del host, con histórico y selección de fechas. Hay un buscador de gráficas y se puede alternar entre host y servicios.

## Historial

Cambios de estado y notificaciones enviadas del host. Un conmutador muestra u oculta las notificaciones y se puede ampliar el rango cargando más días.

![MonitoringHostHistory](/img/krill2/monitoring/vue3/host-history.png)

## Otras pestañas

Aparecen solo cuando el tipo de host las ofrece:

- **Administrativo**: parte administrativa del cliente (nombre, dirección, posición en el mapa) y las **notas** del host.
- **Tecnología**: información técnica del host y listados de puertos de servicio y WANs obtenidos de la provisión y del ACS.
- **Dispositivo**: el equipo instalado y sus puertos, con las pestañas *Información* y *Dispositivos Lan*.
- **Diagnósticos**: tests de diagnóstico en los equipos que los permiten; si no, se indica que el host no puede lanzarlos.
- **Acciones adicionales**: acciones adicionales configuradas para el host.

![MonitoringHostDevice](/img/krill2/monitoring/vue3/host-device.png)
