---
title: Acceso
description: La vista inicial de Krill que sirve como página de acceso.
lang: es-ES
prev: null
next: create-users
tags:
- krill2
- acceso
- oauth
---

# Acceso

La vista inicial de Krill que sirve como página de acceso.

La interfaz web de ***Krill2*** (KrillUI) hace uso del protocolo HTTPS y se accede mediante el siguiente enlace:
- [https://XXX.phicus.es/login](https://XXX.phicus.es/login)

Donde **XXX** representa las 3 siglas del operador asignadas por el equipo de Phicus.

![Acceso a Krill](/img/krill2/main/vue3/login.png)

Para entrar hay que rellenar:

- ***Username***: el nombre de usuario.
- ***Password***: la contraseña de usuario. El icono del ojo, a la derecha del campo, permite ver u ocultar lo que se escribe.

Después se pulsa **Login**. Si el usuario o la contraseña no son correctos, Krill muestra un aviso de error en la esquina superior derecha y se puede volver a intentar.

Bajo el formulario aparece la versión de Krill UI que se está usando.

## Acceso con Google o Microsoft

Si el operador tiene configurado un proveedor externo, el formulario muestra un botón **Login with Google** o **Login with Microsoft**, que lleva a la pantalla de acceso del proveedor.
