---
title: "Advent of Cyber 2026 · Día 1: Who is Home? - Cuentas de usuario"
date: 2026-12-01T09:39:34+01:00
draft: true
summary: "Grupos, usuarios y eventos de acceso."
area: "Advent of Cyber 2026"
plataforma: "TryHackMe"
dificultad: "Fácil"
tags: ["Advent of Cyber", "TryHackMe", "Event Viewer", "Windows"]
herramientas: ["Event Viewer"]
---


## Tema del día
El reto quiere que revisemos las cuentas de usuario de un sistema para saber quien tiene acceso y quien tiene y no debe tenerlo.
Gestión de permisos, revisión de cuentas creadas y logins.


## Tarea
He revisado los tipos de cuenta que existen en **ElfOS**, un sistema similar a **Windows**. Cuentas de invitado (*Guest*) y de administrador. Después he comprobado qué usuarios hay, a qué grupo pertenece cada uno (*Users*, *Admins*, *Backup Operators* y *Users*), cuándo se crearon y cuándo iniciaron sesión, usando el **Visor de eventos** (*Event Viewer*).

{{< figure src="capturas/01_ElfOS.png" alt="ElfOS" caption="Sistema Operativo ElfOS." >}}
{{< figure src="capturas/04_Users-Groups.png" alt="Listado de usuarios del sistema y grupos" caption="Usuarios y grupos." >}}


### Eventos consultados en la práctica
| Event ID | Evento | Por qué importa |
|---|---|---|
| 4624 | Inicio de sesión correcto | Muestra quién entró, cuándo y cómo (ver tipos de inicio de sesión) |
| 4720 | Cuenta de usuario creada | Una cuenta nueva inesperada puede ser una puerta trasera de un atacante |

{{< figure src="capturas/02_Event-4624.png" alt="Evento 4624" caption="Logins realizados en el sistema." >}}
{{< figure src="capturas/03_Event-4720.png" alt="Evento 4720" caption="Cuentas Creadas." >}}


### ¿Cómo lo haríamos desde Windows?
Abriríamos el Visor de Eventos y navegaríamos a la siguiente ruta: **Registros de Windows → Seguridad → Filtrar registro actual** (indicamos ID del evento).
{{< figure src="capturas/05_Viewer-Windows.png" alt="Eventos Windows" caption="Captura logins realizados desde Windows." >}}


### Otros eventos importantes
#### Inicios de sesión
| Event ID | Evento | Por qué importa |
|---|---|---|
| 4625 | Inicio de sesión fallido | Muchos seguidos desde el mismo origen indica *fuerza bruta* o *password spraying* |
| 4634 / 4647 | Cierre de sesión | Permite calcular cuánto duró una sesión |
| 4740 | Cuenta bloqueada | Suele aparecer tras varios 4625, posible ataque de contraseñas |
| 4767 | Cuenta desbloqueada | Quién y cuándo desbloqueó la cuenta |


#### Gestión de cuentas y contraseñas
| Event ID | Evento | Por qué importa |
|---|---|---|
| 4722 | Cuenta habilitada | Reactivar una cuenta antigua (técnica de persistencia) |
| 4725 | Cuenta deshabilitada | Útil para comprobar bajas de empleados |
| 4726 | Cuenta eliminada | Un atacante puede borrar la cuenta que usó para ocultar rastros |
| 4738 | Cuenta de usuario modificada | Cambios en atributos, quitar caducidad de una contraseña |
| 4723 | Intento de cambiar contraseña propia | Cambio hecho por el mismo usuario |
| 4724 | Intento de restablecer contraseña ajena | Sospechoso si no hay petición previa |
| 4732 / 4728 / 4756 | Usuario añadido a un grupo local / global / universal | Añadirse a *Administradores* o *Admins. del dominio*  (escalada de privilegios) |


#### Autenticación en el dominio (Active Directory)
| Event ID | Evento | Por qué importa |
|---|---|---|
| 4768 | Solicitud de ticket Kerberos (TGT) | Registra cada autenticación en el dominio |
| 4769 | Solicitud de ticket de servicio Kerberos | Muchas peticiones con cifrado RC4 pueden indicar *Kerberoasting* |
| 4771 | Fallo de preautenticación Kerberos | El equivalente de un 4625 en el controlador de dominio |
| 4776 | Validación de credenciales (NTLM) | Muchos fallos seguidos indican ataque de contraseñas |


#### Señales de alarma
| Event ID | Evento | Por qué importa |
|---|---|---|
| 1102 | Registro de auditoría borrado | Atacante borrando huellas |
| 4688 | Proceso creado | Muestra qué programas se ejecutan |
| 4698 | Tarea programada creada | Técnica de persistencia |
| 7045 | Servicio instalado (registro *System*) | Herramienta de ataque se instalada como servicio |
| 1001 | Reinició tras error crítico (registro *System*) | Útil para diagnóstico |


## Conclusiones
- **Saber qué cuentas existen es el primer paso para proteger un sistema.** Conocer antes de defender, conviene hacer una revisión periódica de usuarios y grupos para detectar cuentas olvidadas de empleados que ya no están o creadas sin nuestra autorización.
- **Mínimo privilegio.** Cada usuario debe tener solo los permisos necesarios. Cuantas menos cuentas haya de administrador menor es la superficie de riesgo si una de ellas se ve comprometida. 
La cuenta de invitado debería estar deshabilitada salvo que sea necesaria.
- **Lectura de eventos en conjunto.** Un ID 4720 (cuenta creada), seguido de un 4732 (cuenta añadida a Administradores) y de un 4624 (primer inicio de sesión) es un patrón típico en el que el atacante se crea su propio acceso.
- **El contexto.** Un inicio de sesión no es sospechoso, pero si ocurre a las 3 de la madrugada, desde un equipo que no es habitual o con una cuenta antigua lo es.


