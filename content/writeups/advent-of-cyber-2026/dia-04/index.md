---
title: "Día 4: /home Alone - Primeros pasos en Linux"
date: 2026-12-04
draft: false
summary: "Fundamentos de la terminal de Linux aplicados a un caso real: revisión de un equipo de pruebas para saber qué tiene instalado, qué está en marcha y qué podría usar un atacante."
area: "Advent of Cyber 2026"
plataforma: "TryHackMe"
dificultad: "Fácil"
tags: ["Advent of Cyber", "TryHackMe"]
herramientas: []
---


## Tema del día

Antes de defender un sistema hay que saber **qué tiene**, qué equipos existen, qué se está ejecutando y qué podría aprovechar un atacante. El reto consiste en hacer inventario de una máquina de pruebas olvidada en el centro de datos, con credenciales antiguas que nadie recuerda de cuándo son.

Para eso se usa la terminal de Linux, la herramienta básica de cualquier. La mayoría de servidores funcionan con Linux y muchas veces la única forma de investigarlos es por línea de comandos a través de SSH.

## Tarea
### Conexión a la máquina
Acceso a la máquina por SSH con las credenciales proporcionadas.

```bash
ssh usuario@IP_DE_LA_MAQUINA
```

{{< figure src="capturas/credenciales-conexion.png" alt="ssh-conn" caption="" >}}

### Reconocimiento
Lo primero al entrar en un sistema desconocido es situarse, saber que usuario somos y en que ruta estamos.

| Comando | Qué hace | Por qué importa |
|---|---|---|
| `whoami` | Muestra el usuario con el que has iniciado sesión | Saber con qué permisos trabajas |
| `hostname` | Muestra el nombre del equipo | Confirmar que estás en la máquina correcta |
| `pwd` | Muestra la carpeta en la que estás | Donde estás en el sistema de archivos |
| `ls` | Lista el contenido de una carpeta  | Ver qué hay, incluidos archivos que no se muestran a simple vista |
| `cd` | Cambia de carpeta | Moverse por el sistema |

{{< figure src="capturas/reconocimiento.png" alt="recon" caption="Haciendo un reconocimiento del equipo." >}}

### Información del sistema
| Comando | Qué hace | Por qué importa |
|---|---|---|
| `uptime -p` | Tiempo que lleva encendido el equipo | Un equipo sin reiniciar probablemente no tiene las actualizaciones al día |
| `lsb_release -a` | Distribución y versión de Linux | Las **vulnerabilidades** se publican por versión, importante conocerla para saber si te afecta un **CVE** |
| `free -h` | Memoria RAM usada y libre | Un consumo extraño puede indicar que un *proceso malicioso* está activo |
| `df -h` | Espacio en disco | Un disco lleno de repente puede indicar *exfiltración* o *logs desbordados* |

{{< figure src="capturas/info-sistema.png" alt="system-info" caption="Información del sistema analizado." >}}

### Leyendo archivos
| Comando | Qué hace |
|---|---|
| `cat archivo` | Muestra el contenido completo de un archivo |
| `comando \| less` | Muestra la salida página a página; útil con archivos o salidas largas (salir con `q`) |

{{< figure src="capturas/leer-archivos.png" alt="file-notes" caption="Leyendo el archivo notes.txt" >}}

### Investigando servicios
Un servicio es un programa que se ejecuta en segundo plano. Uno desconocido puede ser una puerta trasera y usarse manera maliciosa.

| Comando | Qué hace |
|---|---|
| `systemctl list-units --type=service` | Lista los servicios del sistema |
| `systemctl status nombre` | Muestra el estado de un servicio, qué ejecuta y sus últimos registros |


{{< figure src="capturas/services.png" alt="" caption="Listado de algunos servicios." >}}
{{< figure src="capturas/services-status.png" alt="serv-status" caption="Status del servicio ssh." >}}

### Obteniendo la flag
El reto nos pide obtener una flag, para ello tenemos que navegar por el sistema de archivos

Nos dan ciertas pistas por donde buscar (/var/www/) y nos dicen que está en un script.
{{< figure src="capturas/var-www-script.png" alt="var-www" caption="Navegando a la ruta." >}}


Tenemos que buscar donde está la flag y introducirla en el reto.
{{< figure src="capturas/flag-script.png" alt="flag" caption="Flag del reto." >}}

> **Grep**. Usando **grep** la podemos obtener de manera más sencilla y es la manera correcta para hacerlo, si el archivo fuese muy largo sería complicado leerlo todo para ver cual es la flag, al saber que empieza con THM\{ lo buscamos con grep y lo obtenemos en segundos*.

{{< figure src="capturas/grep-flag.png" alt="grep" caption="Flag del reto usando grep." >}}


## Conclusiones
- **No se puede defender lo que no se conoce.** Hacer inventario es el punto de partida, si no sabemos qué equipos hay, qué se ejecutan ni quién tiene acceso, cualquier medida que tomemos no será completa.
- **Las máquinas olvidadas son un riesgo real.** Un equipo abandonado suele tener el **sistema desactualizado**, **servicios vulnerables** que nadie vigila y **credenciales antiguas** que siguen funcionando. Es justo lo que busca un atacante para usar como puerta trasera.
- **La importancia de los servicios.** Un servicio se ejecuta en segundo plano, arranca con el sistema y pasa desapercibido. Usar servicios es una de las formas más comunes de **persistencia**, así que revisar qué servicios hay en una máquina y qué ejecutan es una parte de cualquier investigación.
- **La importancia de los comandos.** Saber que usuario eres, en que ruta estás, qué versión usa el sistema, cuánto tiempo lleva encendido y qué servicios tiene nos permite hacernos una idea del estado de un equipo.
- **La terminal de Linux es imprescindible.** La mayoría de servidores funcionan con **Linux** y muchas veces la única forma de investigarlos es por SSH desde su línea de comandos. Moverse con soltura es clave.
- **En un SOC**. Los equipos que no están inventariados no envían logs al SIEM, así que cualquier actividad en ellos pasa completamente desapercibida.

