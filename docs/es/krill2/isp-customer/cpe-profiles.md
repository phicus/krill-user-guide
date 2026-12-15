---
title: ISP Customer | Perfiles de CPE
description: Listado y gestión de perfiles de CPE.
lang: es-ES
prev: potses
next: contexts
tags:
- krill2
- módulo
- isp
- perfiles
- cpe-profiles
- realm
---
# ISP Customer | Perfiles de CPE

Un **perfil de CPE** es una tarifa: define la velocidad de bajada y de subida que recibe un CPE y, según la tecnología, otros parámetros de acceso. Los perfiles se diferencian por tecnología (GPON, WiMAX, DOCSIS, G.HN) y se asignan a los CPEs en su campo **Perfil de velocidad**.

![Lista de perfiles de CPE](/img/krill2/isp-customer/vue3/cpe-profiles.png)

## Qué muestra la lista

**ID**, **Realm**, **Tecnología**, **Nombre**, **Etiqueta**, **Acceso a Internet**, **Perfil de Bajada**, **Perfil de Subida** y **Total de CPEs**, el número de CPEs que usan ese perfil. Conviene mirarlo antes de borrar o cambiar un perfil.

La lista se puede ordenar y exportar a CSV. El selector de **Realm** muestra los perfiles de un realm o todos.

## Crear un perfil

1. Pulsa **Crear perfil de CPE** en la cabecera.
2. Rellena el formulario:

| Campo | Qué poner |
| --- | --- |
| **Nombre** | Nombre descriptivo del perfil. Obligatorio. |
| **Etiqueta** | Etiqueta de configuración para determinadas tecnologías. Obligatoria. |
| **Tecnología** | Tecnología a la que se aplica. |
| **Perfil de bajada** | Velocidad de bajada. Obligatorio. |
| **Perfil de subida** | Velocidad de subida. Obligatorio. |
| **Acceso a Internet** | Si el perfil da acceso a Internet. |

3. Pulsa **Añadir perfil de CPE**.

## Editar y eliminar

- El lápiz de la columna **Acciones** abre el mismo formulario con los datos del perfil. Los cambios se guardan con **Actualizar perfil de CPE**.
- La papelera elimina el perfil, tras pedir confirmación. También se pueden marcar varios y usar Eliminar seleccionados. La acción no se puede deshacer.

::: warning
La tarifa que se asigne a un CPE debe haberse definido también en el equipo de red que la aplica, como la OLT en GPON.
:::
