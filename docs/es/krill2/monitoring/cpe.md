---
title: Monitoring | Ficha del CPE
description: Ficha técnica del CPE
lang: es-ES
prev: host
next: search
tags:
- krill2
- módulo
- monitoring
- cpe
- services
---
# Monitoring | Ficha del CPE

[[toc]]

Vista orientada a **soporte** para un CPE gestionado por TR-069. Reúne la información de los servicios de Krill, en tiempo real y con histórico, y es desde donde se lanzan las acciones sobre el equipo del cliente.

![MonitoringCPE](/img/krill2/monitoring/vue3/cpe-overview.png)

La ficha tiene seis pestañas en el menú izquierdo. 

- **General**: información básica, servicios y línea de tiempo.
- **Configuración**: ajustes del equipo, incluidos los de radio WiFi.
- **Dispositivos**: equipos conectados por LAN y WiFi.
- **Diagnósticos**: ping, DNS, test de velocidad, traceroute y site survey WiFi.
- **Gráficas**: métricas del CPE, con gráficas en tiempo real.
- **Acciones adicionales**: solo aparece si hay acciones configuradas.

::: tip
Las pestañas Dispositivos, Diagnósticos y Gráficas quedan **desactivadas** si el CPE no ofrece datos para ellas. Diagnósticos también se desactiva si el ACS no responde al ping.
:::

## Cabecera y acciones

En la cabecera se ve el estado del CPE, el teléfono (POTS) asociado y los accesos a *Tareas*, *Historial* y *Línea de tiempo*. El desplegable con el nombre del CPE da acceso a:

- **Tiempo de actividad**: tiempo que lleva operando sin interrupciones desde su último reinicio.
- **Ver información del check del CPE**: muestra en un panel lateral la información del check.
- **Copiar nombre del CPE**: copia el nombre del equipo al portapapeles.
- **Reiniciar**: reinicia la ONT.
- **Desprovisionamiento**: desprovisiona la ONT; elimina sus service ports de la OLT.
- **Reprovisionamiento**: reprovisiona la ONT; elimina sus service ports y los vuelve a insertar.
- **Reset. Fábrica**: pone la ONT a fábrica.
- **Reconfigurar**: reconfigura la ONT con una sesión ACS.
- **Editar en Clientes**: abre en otra pestaña la parte Customer del CPE.
- **Mostrar in WorldMap**: abre en otra pestaña una búsqueda con ese CPE en el Worldmap.
- **Tabla CDR**: filtra las llamadas del teléfono asociado al CPE.
- **Visor de CWMP**: filtra las sesiones TR-069.

## Resumen

El resumen agrupa en una sola pantalla:

- El **estado** de registro y los **servicios** del CPE como chips de color.
- Los datos del **cliente** (nombre, dirección y notas), cuando el CPE está asociado a uno.
- Un esquema del **equipo** con sus puertos, las redes WiFi (SSID) de 2,4 y 5 GHz y el interruptor de Internet/CPE.
- La **OLT y el puerto** al que está registrada, el perfil de velocidad y las etiquetas de registro.
- Los datos técnicos (modelo, número de serie, distancia a la OLT), las IPs y las gráficas en tiempo real de **ancho de banda** y de **Tx/Rx**.

### Línea de tiempo de servicios

Cada CPE puede tener varios servicios que incluyen los últimos mensajes de salida y sus métricas (cuando estén disponibles). Se dibujan en una línea de tiempo con el histórico de cada uno, añadiendo los eventos importantes (cambios de IP, eventos de provisión).

Esta es una lista de los servicios más uasdos agrupados por tecnología:

**GPON**:
* **dhcp**: Devuelve la información de la IP (solamente si la IP ha sido gestionada internamente por el servidor DHCP de Phicus)
* **pppoe/ipoe**: Obtiene la información del accounting de Radius (solo si la sesión ha sido proporcionada internamente por el servidor Radius de Phicus)
* **provision**: Retorna la información de registro (solo si la provisión es realizada por Krill)
* **qos**: Obtiene la calidad de servicio, snr (el ratio de señal/ruido) y otros parámetros (solo si Krill monitoriza el QoS del CPE)
* **tr069**: Retorna la información de las sesiones ACS (solo si el CPE implementa el protocolo TR069)
* **txrx**: Obtiene los parámetros de transmisión y recepción de señal
* **voice[X]**: Relacionado con el registro de la PBX (soli si el CPE tiene soporte de Voz, la [X] está relacionada con el número del puerto POTS)

**DOCSIS**:
* **docsis**: Obtiene los canáles inválidos para downstream/upstream.
* **dhcp**: Devuelve la información de la IP (solamente si la IP ha sido gestionada internamente por el servidor DHCP de Phicus)
* **downstream**: Devuelve los niveles de señal en bajada
* **provision**: Retirna la información de registro (solo si la provisión es realizada por Krill)
* **qos**: Obtiene la calidad de servicio, snr (el ratio de señal de ruido) y otros parámetros (solo si Krill monitoriza el QoS del CPE)
* **tr069**: Retorna la información de las sesiones ACS (solo si el CPE implementa el protocolo TR069)
* **upstream**: Devuelve los niveles de señal en subida
* **voice[X]**: Relacionado con el registro de la PBX (soli si el CPE tiene soporte de Voz, la [X] está relacionada con el número del puerto POTS)

**G.HN**:
* **dhcp**: Devuelve la información de la IP (solamente si la IP ha sido gestionada internamente por el servidor DHCP de Phicus)
* **pppoe**: Obtiene la información del accounting de Radius (solo si la sesión ha sido proporcionada internamente por el servidor Radius de Phicus)
* **qos**: Obtiene la calidad de servicio, snr (el ratio de señal de ruido) y otros parámetros (solo si Krill monitoriza el QoS del CPE)
* **setup**: Retorna la longitud del cable y el snr (el ratio de señal/ruido)
* **tr069**: Retorna la información de las sesiones ACS (solo si el CPE implementa el protocolo TR069)
* **voice[X]**: Relacionado con el registro de la PBX (soli si el CPE tiene soporte de Voz, la [X] está relacionada con el número del puerto POTS)

**WIMAX**:
* **dhcp**: Devuelve la información de la IP (solamente si la IP ha sido gestionada internamente por el servidor DHCP de Phicus)
* **info**: Obtiene el modelo del CPE y la versión de firmware
* **downstream**: Devuelve los niveles de señal en bajada
* **pppoe**: Obtiene la información del accounting de Radius (solo si la sesión ha sido proporcionada internamente por el servidor Radius de Phicus)
* **qos**: Obtiene la calidad de servicio, snr (el ratio de señal de ruido) y otros parámetros (solo si Krill monitoriza el QoS del CPE)
* **radio**: Obtiene el tiempo de la señal en el aire y los datos tanto de subida como de bajada
* **setup**: Retorna la distancia hasta el AP así como el tiempo que está UP
* **tr069**: Retorna la información de las sesiones ACS (solo si el CPE implementa el protocolo TR069)
* **upstream**: Devuelve los niveles de señal en subida
* **voice[X]**: Relacionado con el registro de la PBX (soli si el CPE tiene soporte de Voz, la [X] está relacionada con el número del puerto POTS)

## Ajustes

Permite configurar los canales WiFi, la potencia de transmisión, el cambio de canal y los ajustes de cada SSID. También se muestran las WANs obtenidas de la provisión y del servicio ACS.

## Dispositivos

Equipos conectados al CPE por LAN y WiFi, con su nombre, banda de frecuencia, SSID, IP, MAC, etc. El botón Recargar dispositivos pide al equipo una lista actualizada; la fecha indica cuándo se solicitó por última vez.

## Diagnósticos

Si el CPE lo permite, se pueden lanzar tests para un diagnóstico rápido de la conexión del cliente y del WiFi:

- **Ping**, eligiendo a qué IP hacerlo desde el equipo.
- **DNS**, eligiendo el destino a resolver.
- **Test de velocidad**, para comprobar la velocidad del servicio.
- **Traceroute**.
- **Site survey WiFi**, para ver la ocupación de las redes y el ruido en los canales de las antenas.

## Gráficas

Ancho de banda cursado, Tx/Rx, atenuación, pondesv y cualquier otra métrica del CPE, con histórico y selección de fechas. Las gráficas pueden mostrarse en tiempo real.

## Acciones extra

Solo aparece si hay acciones configuradas para el CPE, por ejemplo elegir entre dos estaciones base de Albentia cercanas para repartir clientes de forma equitativa, o escoger el archivo de actualización de firmware en CPEs Linksys.
