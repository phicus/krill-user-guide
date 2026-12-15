---
title: Logger
description: Registro de quién hizo qué en la plataforma, tanto en la administración como en la API.
lang: es-ES
prev: null
next: admin-logs
tags:
- krill2
- módulo
- logger
- registros
- admin
- api
---
# Logger (Registros)

**Logger** registra quién hizo qué en la plataforma. Sirve para auditar los cambios hechos desde la administración, para ver qué peticiones recibe la API y para encontrar el origen de un error cuando hay un CRM u otro sistema externo integrado con Krill.

El menú lateral tiene tres entradas:

| Entrada | Qué muestra |
| --- | --- |
| **Panel de Registros** | Un resumen de la actividad de las últimas 24 horas. Es esta página. |
| [**Log del Admin**](/es/krill2/logger/admin-logs.html) | Las acciones hechas en la administración: altas, cambios y borrados. |
| [**Reportes de API**](/es/krill2/logger/api-reports.html) | Las peticiones recibidas por la API, con su resultado y sus datos. |

## El panel de registros

![Panel de registros](/img/krill2/logger/vue3/dashboard.png)

La pantalla de inicio, **Logger Dashboard**, tiene dos partes:

- **Menu Shortcuts**: un acceso directo a **Admin Logs** y otro a **API Reports**.
- **Latest API requests**: las últimas peticiones a la API, con método y ruta, usuario, dirección IP de origen y cuánto hace que se recibieron. Al pulsar una fila se abre esa petición en **Reportes de API**. **View all** abre la lista completa.
