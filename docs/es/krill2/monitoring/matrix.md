---
title: Monitoring | Matrix
description: Listado de host y servicios con métricas.
lang: es-ES
prev: problems
next: host-groups
tags:
- krill2
- módulo
- monitoring
- matrix
---
# Monitoring | Matrix

Matrix es una tabla comparativa de los elementos encontrados, con **una columna por métrica**, que permite ver de una vez las métricas registradas y los datos de registro o administrativos de los hosts.

Sin ninguna búsqueda no muestra datos: hay que buscar algo en la barra superior o usar uno de los favoritos globales o las últimas búsquedas realizadas que se muestran.

![MonitoringMatrixEmpty](/img/krill2/monitoring/vue3/list-matrix.png)

Una vez hecha una búsqueda se muestra la tabla de resultados, junto con cuántos elementos se han encontrado.

Desde la cabecera se puede:

- Alternar entre Hosts y Servicios.
- Elegir las columnas visibles. Algunos grupos se cargan solos según la búsqueda sea de hosts o de servicios, y otros se añaden según los servicios y métricas existentes.
- Ordenar por una métrica.
- Exportar el resultado a CSV.
- Activar la actualización automática.

Las columnas básicas son Host/Servicio, fecha del último cambio y, solo para hosts, ancho de banda de bajada/subida y dirección IP.

::: tip
Los grupos de columnas de *Registro* y *Administrativos*, que solo se muestran para hosts, agrupan la OLT o CMTS donde está registrado el equipo, el número de serie, la MAC, los perfiles de subida/bajada, el modelo y los datos del cliente.
:::

## Favoritos

Matrix trae seis favoritos predefinidos en el menú lateral; todos filtran por servicios y ordenan por impacto de negocio. 
