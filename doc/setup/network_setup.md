# Network Setup
---

   Table of Contents:

[TOC]

---

## Setup 

At this moment, we assume you have completed the [previous tutorial](installation.md).

Para poder trabajar en red con otros computadores, se debe configurar apropiadamente las variables de entorno de bender:
```
$ gedit ~/bender.sh
```

- `BENDER_IP`: ip del pc.
- `BENDER_MASTER`: ip del master, quien correrá `roscore`
- `BENDER_USE_NETWORK`: `true` para activar el trabajo por red,  de lo contrario `false` 

*obs*: Las ip's se escriben como sigue: `BENDER_IP="192.168.0.160"`


Con lo anterior, debería ser posible lanzar `$ roscore` en el master y que en el hijo, el comando `$ rostopic list` funcione adecuadamente. 

---
[Go To Next Step](multiple_machines.md)