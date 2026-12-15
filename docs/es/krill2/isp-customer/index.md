---
title: ISP Customer
description: Gestión de clientes, CPEs, líneas telefónicas y perfiles.
lang: es-ES
prev: null
next: customers
tags:
- krill2
- módulo
- isp
- clientes
- cpes
- realm
---
# ISP Customer

**ISP** (en el idioma español, **Clientes**) es la aplicación donde se dan de alta, modifican y dan de baja los clientes del operador y los equipos que tienen en casa.

![Resumen de ISP](/img/krill2/isp-customer/vue3/dashboard.png)

Su menú contiene los siguientes elementos:

- Customers: Apartado destinado a los datos administrativos de los clientes
- CPEs: Apartado destinado a los datos de los equipos que se conectarán en las instalaciones finales
- POTs: Apartado destinado a los datos telefónicos asociados a los CPEs
- CPE Profiles: Apartado destinado a las diferentes tarifas usables por las tecnologías en los CPEs: En el mismo apartado se manejan las velocidades de GPON, WiMAX, Docsis y G.HN
- Contexts: Apartado destinado a los contextos de llamada que la PBX usará para permitir o no permitir llamar a los destinos escogidos
    
::: tip Relación CUSTOMERS – CPEs
Customer es a lo que llamamos cliente. CPE es a lo que llamamos terminal del abonado que permite la conexión final en casa del cliente (pueden ser las antenas en WiMAX, las ONTs en Fibra y los CMs en DOCSIS).
Un customer puede tener varios CPEs. Un CPE no puede pertenecer a varios customers a la vez. 
:::
## Conceptos básicos

| Concepto | Qué es |
| --- | --- |
| **Cliente** (*customer*) | La persona o entidad a la que se presta el servicio. Un cliente puede tener varios CPEs. |
| **CPE** | El equipo que se instala en casa del cliente y le da servicio: una ONT en GPON, una antena o router en WiMAX, un cable módem en DOCSIS o un router en G.HN. Un CPE solo pertenece a un cliente. |
| **POTS** | Una línea telefónica de un CPE. Se configura dentro de la ficha del CPE. |
| **Perfil de CPE** | Una tarifa de acceso: la velocidad de bajada y de subida de una tecnología. |
| **Contexto** | Un conjunto de reglas de llamada que decide a qué destinos puede llamar una línea POTS. |
| **Realm** | El dominio al que pertenece cada cliente. Casi todas las pantallas trabajan sobre un realm. |

::: tip Realms
En la cabecera de cada lista hay un selector **Realm**. Con **Todos los realms** se ven todos los datos; si se elige uno, la lista muestra solo los de ese realm. Al crear un cliente hay que indicar el realm al que pertenece.
:::

La pantalla de inicio (**Home**) muestra un acceso directo a cada uno de estos apartados (**Menu Shortcuts**).

## Cómo se trabaja con las listas

Todas las listas de ISP funcionan igual:

- **Búsqueda.** La barra superior filtra la lista. En Clientes es de texto libre; en CPEs admite filtros `clave:valor`.
- **Filtros en la URL.** La búsqueda, la página, el número de filas y el orden se guardan en la dirección de la página. Copiarla comparte el mismo resultado con otro usuario.
- **Columnas.** El selector de columnas (icono de columnas en la esquina de la tabla) permite mostrar u ocultar columnas. La elección se recuerda para cada usuario.
- **Selección múltiple.** Las casillas de la primera columna permiten seleccionar filas y aplicar acciones en bloque.
- **Exportar a CSV.** El botón **Exportar a CSV** descarga lo que muestra la lista. Hay que quedarse en la pantalla mientras dura la exportación.
- **Borrados.** Siempre piden confirmación, avisan de lo que se borrará con ellos y no se pueden deshacer.

