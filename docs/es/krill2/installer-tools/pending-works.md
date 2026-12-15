---
title: Installer Tools | Trabajos Pendientes
description: Vincular una ONU a un CPE de cliente y seguir su estado desde el móvil.
lang: es-ES
prev: index
next: null
tags:
- krill2
- módulo
- herramienta del instalador
- installer-tools
- gpon
- onu
---
# Installer Tools | Trabajos Pendientes

**Trabajos Pendientes** es la pantalla de trabajo del instalador. Con ella se vincula la ONU recién instalada al CPE de su cliente y, a continuación, se sigue su estado para saber si la instalación es correcta.

![Trabajos Pendientes](/img/krill2/installer-tools/vue3/pending-works.png)

## Vincular una ONU a un CPE

El formulario tiene cuatro campos y una sección de ajustes adicionales.

1. **Seleccionar un CPE de Cliente.** Empieza a escribir para buscar entre los CPEs GPON. Cada resultado muestra el CPE, el cliente (con su ID externo, si lo tiene), el perfil, la **Dirección** y las **Notas**, para que puedas confirmar que es el cliente que tienes delante.
2. **Confirmación de coordenadas.** Escribe las coordenadas (latitud,longitud) o pulsa el botón de ubicación (**Obtener coordenadas**) para tomar las del teléfono. El navegador te pedirá permiso para acceder a la ubicación. Las coordenadas son opcionales: si hay, se guardan en el CPE.
3. **Seleccione un número de serie.** Hay tres formas:
   - Escribirlo a mano.
   - Desplegar la lista y elegir una de las ONUs sin configurar.
   - Pulsar la lupa (**Buscar ONUs sin configurar en las OLT**) para ver el listado de **ONUs sin configurar** agrupado por OLT. Cada ONU muestra su número de serie (**S/N**), su **FSP** y su **Modelo**. Las ONUs que ya estás siguiendo aparecen deshabilitadas.

   El número de serie debe tener 12 o 16 caracteres.
4. **Modelo de CPE.** Elige el modelo (cada uno indica su fabricante y si es *Router* o *Bridge*). Si no eliges ninguno, se deduce de la propia ONU al seleccionar su número de serie.

5. Pulsa **Validar datos**. El botón no se activa hasta que hay un CPE y un número de serie válido.

Al terminar aparece el aviso **¡CPE actualizado correctamente!**, el formulario se vacía y el CPE pasa a la lista **Seguimiento de CPEs** de esta misma pantalla.

### Ajustes adicionales

El panel desplegable **Ajustes adicionales** reúne datos opcionales que se envían junto con la vinculación:

| Campo | Notas |
| --- | --- |
| **SSID** | Nombre de la red WiFi. Máximo 32 caracteres. |
| **Contraseña Wi-Fi** | Entre 8 y 64 caracteres. |
| **DSN** | No puede ser igual al número de serie. |
| **Topología (NAP)** | Solo aparece si tu usuario tiene acceso al módulo GIS. Permite buscar la NAP por nombre o elegirla en un mapa centrado en tu ubicación. |

::: warning Salir con el trabajo a medias
Si has elegido un CPE o un número de serie y sales de la pantalla sin validar, la aplicación pide confirmación antes de descartar el trabajo.
:::

## Seguir un CPE vinculado

Tras validar, el equipo aparece en **Seguimiento de CPEs**, pendiente de recibir datos. Cuando llegan, la lista muestra para cada uno:

- Un indicador de estado: un punto de color si el equipo está en línea (el color refleja el nivel de TxRx) o un icono de alerta si hay un problema.
- El nombre del CPE y su número de serie (**S/N**), y su IP.
- El registro en la OLT (**Reg**).
- Los niveles ópticos (**TxRx**).
- El tiempo de actividad (**Tiempo de actividad**), cuando el equipo está en línea.

Estos datos permiten al técnico saber si debe hacer algo más en la instalación. El botón de refrescar de la tarjeta recarga el estado de todos los equipos.

El menú de los tres puntos de cada CPE ofrece:

| Acción | Qué hace |
| --- | --- |
| **Monitor de CPE** | Abre el CPE en Monitoring. |
| **Desvincular** | Desprovisiona el equipo y le quita el número de serie, para volver a empezar con otra ONU. Pide confirmación (**Sí, desvincular**) y el CPE desaparece de la lista. |
| **Eliminar seguimiento del CPE** | Quita el CPE de tu lista de seguimiento sin tocar el equipo. Pide confirmación (**Sí, eliminar**). |

::: tip Cambiar una ONU defectuosa
Si la ONU no funciona y hay que sustituirla: **Desvincular** el CPE, y luego repite la vinculación con el número de serie de la nueva ONU.
:::

Más adelante se pueden ver más datos de monitorización o modificar el CPE en su ficha de [ISP Customer](/es/krill2/isp-customer/cpes.html).

## Errores

Si algo falla (cargar los datos, obtener las coordenadas, guardar el CPE), aparece un aviso rojo con el motivo y un botón **Reintentar** que repite la operación. Si Krill rechaza algún dato, el motivo se muestra en ese mismo aviso.
