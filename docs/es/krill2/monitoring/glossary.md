---
title: Monitoring | Glosario
description: Términos usados en Monitoring.
lang: es-ES
prev: search
next: null
tags:
- krill2
- módulo
- monitoring
- glosario
---
# Monitoring | Glosario

| Término | Significado |
|---|---|
| Host | Equipo monitorizado: CPE, OLT, router, switch, AP… |
| Servicio | Comprobación concreta sobre un host (por ejemplo `tr069`, `downstream`, `qos`) |
| Estado hard / soft | *Hard*: el estado se ha confirmado tras varias comprobaciones. *Soft*: aún no |
| Alarma | Problema no gestionado que requiere atención |
| Gestionado (*handled*) | Problema ya reconocido o dentro de una parada programada |
| Reconocer (*acknowledge*) | Marcar un problema como visto para que deje de contar como pendiente |
| Parada (*downtime*) | Periodo en el que un elemento no se vigila a efectos de alarma |
| Impacto de negocio | Nivel de 0 a 5 que indica lo importante que es un elemento para el servicio |
| Intermitencia (*flapping*) | Cambios de estado repetidos en poco tiempo |
| CPE | Equipo en casa del cliente |
| OLT, PON, ONU | Cabecera GPON, su árbol óptico y el equipo terminal del cliente |
| NAP | Punto de acceso óptico de la red de distribución |
| TR-069 / CWMP | Protocolo con el que el ACS gestiona los CPEs |
| ACS | Servidor que gestiona los CPEs por TR-069 |
| Realm | Dominio o red lógica a la que pertenece un elemento |
| Dnrx / Uptx | Potencia recibida en bajada y transmitida en subida, en dBm |
| Perfdata | Métricas numéricas que devuelve una comprobación |
