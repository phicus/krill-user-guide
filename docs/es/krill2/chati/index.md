---
title: Chati
description: Analizador de conversaciones de Slack y panel de conversaciones pendientes.
lang: es-ES
prev: null
next: null
sidebar: auto
tags:
- krill2
- módulo
- chati
- slack
- conversaciones
---
# Chati

**Chati** analiza las conversaciones de Slack del equipo de soporte. Ofrece dos herramientas:

- el **Analizador de Conversaciones**, que resume por canal las conversaciones ya cerradas (volumen, frecuencia y duración), y
- el **panel lateral de Conversaciones**, que está disponible en todas las aplicaciones de Krill, separa las conversaciones pendientes, contestadas y cerradas, avisa de las nuevas pendientes y permite abrir cada una en Slack.

La aplicación se abre en `/chati` y aparece en el menú de aplicaciones como **Chati**.

## Analizador de Conversaciones

La pantalla principal muestra una fila por canal de Slack con sus conversaciones cerradas. Mientras Chati descarga las conversaciones (se obtienen paginadas) se muestra una barra de progreso; la tabla se completa al terminar.

| Columna | Qué indica |
| --- | --- |
| **Canal** | Nombre del canal de Slack. |
| **Nivel** | Nivel del canal, de 0 a 4, con una etiqueta de color (**Nivel 0** en gris, 1 verde, 2 amarillo, 3 naranja y 4 rojo). |
| **Conversaciones** | Número de conversaciones cerradas del canal. |
| **Conversaciones Mensuales** | Conversaciones del canal por mes. |
| **Primera Conversación** | Fecha de la primera conversación. |
| **Última Conversación** | Fecha de la última conversación. |
| **Duración media** | Duración media de las conversaciones. |
| **Duración total** | Suma de las duraciones. |

- La tabla se ordena por **Conversaciones**, de mayor a menor, y pulsando la cabecera de otra columna se cambia el orden. Muestra 15 filas por página.
- El campo **Buscar...** de la barra superior filtra los canales de la tabla.
- A la izquierda del campo se indica cuándo se descargaron los datos (**Actualizado ...**). El botón **Actualizar** de la barra vuelve a descargarlos.
- Si la descarga falla, aparece **No se pudieron cargar las conversaciones** con el botón **Reintentar**. Si no hay ninguna conversación cerrada, la tabla muestra **No se encontraron conversaciones cerradas**.

## Gráfica de un canal

Pulsa la fila de un canal para abrir su análisis. Las gráficas de barras muestran dos series por periodo, **Total de Conversaciones** y **Total de Minutos**, y se organizan en tres pestañas:

| Pestaña | Qué muestra | Selectores |
| --- | --- | --- |
| **Año** | Una barra por año. | Ninguno. |
| **Mes** | Una barra por mes del año elegido. | **Año** |
| **Semana** | Una barra por semana del mes elegido. | **Año** y **Mes** |

1. Abre la pestaña **Año** para ver todos los años del canal.
2. Pulsa la barra de un año: se abre la pestaña **Mes** con ese año seleccionado.
3. Pulsa la barra de un mes con conversaciones: se abre la pestaña **Semana** con ese mes.

También puedes cambiar de pestaña directamente y elegir el **Año** y el **Mes** en los selectores de la barra superior. Si abres **Mes** o **Semana** sin haber elegido periodo, la pantalla te pide que selecciones un año (**Por favor, seleccione cualquier año en el selector superior**) o un año y un mes. El selector de **Mes** solo ofrece los meses que tienen conversaciones.

En la misma barra, el selector de canal permite saltar a otro canal sin volver a la tabla, y la flecha (**Volver a los canales**) regresa al analizador. La pestaña, el año y el mes elegidos se guardan en la dirección de la página, por lo que copiarla comparte la misma vista.

::: tip Canal no encontrado
Si el canal de la dirección no está entre las conversaciones cargadas, se muestra **El canal ... no está en las conversaciones cargadas** con un botón para volver a los canales.
:::

## Panel lateral de Conversaciones

El panel de **Conversaciones** se abre desde el botón con icono de mensaje de la barra superior, y está disponible en cualquier aplicación de Krill, no solo en Chati. Se cierra con el botón **Cerrar** de su cabecera. La aplicación recuerda si lo dejaste abierto o cerrado.

El panel tiene tres pestañas, cada una con su contador de colores:

| Pestaña | Qué contiene |
| --- | --- |
| **Pendiente** | Conversaciones a la espera de respuesta. Es la pestaña que se abre por defecto. |
| **Contestado** | Conversaciones que ya ha respondido el equipo. |
| **Cerrado** | Conversaciones cerradas. |

Cada conversación muestra el canal, el autor del último mensaje, hace cuánto se escribió (**ahora mismo**, **hace 5 min**, **hace 2 h**, **hace 3 d**), el mensaje y los avatares de los participantes. En la pestaña **Pendiente**, al pasar el ratón sobre el mensaje se ve el texto completo. Si una pestaña está vacía, indica **¡No se encontraron conversaciones!**

El botón del panel lleva una insignia roja con el número de conversaciones pendientes. El panel se actualiza solo; si alguna de las listas no se puede actualizar, avisa con **Algunas conversaciones no se pudieron actualizar** y el botón **Reintentar**.

### Abrir una conversación en Slack

Pulsa una conversación del panel. Se abre en una pestaña nueva: en la aplicación de Slack si la instalación de Krill tiene configurado el espacio de trabajo y, si no, en Slack en el navegador.

### Avisos de nuevas conversaciones pendientes

Cuando aparecen conversaciones pendientes nuevas, o llega un mensaje nuevo a alguna de ellas, Chati avisa de varias formas:

- **Sonido.** Suena un aviso cuando la ventana de Krill no tiene el foco.
- **Notificación del escritorio.** Con el texto `canales: ¡Nuevas conversaciones pendientes!` (con las tres primeras letras de cada canal). La primera vez, el navegador pide permiso para mostrarlas.
- **Título de la pestaña.** Parpadea con el número de pendientes, por ejemplo `(3)`. Cuando ya no queda ninguna pendiente, el título se restaura.

::: warning Para que suene hay que hacer clic antes
Los navegadores solo permiten reproducir sonido tras una interacción del usuario. Mientras no hayas hecho clic en la ventana de la aplicación, el icono del panel aparece tachado (mensaje desactivado) y al pasar el ratón por encima se lee **Haga clic en la ventana de la aplicación para habilitar las notificaciones de sonido**. Tras el primer clic el icono cambia y el aviso pasa a **Notificaciones de sonido habilitadas**.
:::

::: tip Modo triaje
Los avisos dependen de la preferencia **Triaje** (habilitada por defecto). Con el triaje activo, el panel se actualiza cada 30 segundos y genera los avisos; con el triaje desactivado se actualiza cada 5 minutos y no avisa.
:::
