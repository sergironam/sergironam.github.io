---
title: "Día 3: Gone Phishing - ¿Qué es el Phishing?"
date: 2026-12-03
draft: false
summary: "Qué es el Phishing, funcionamiento, de que se aprovecha y como evitarlo."
area: "Advent of Cyber 2026"
plataforma: "TryHackMe"
dificultad: "Fácil"
tags: ["Advent of Cyber", "TryHackMe", "Phishing"]
herramientas: []
---


## Tema del día
El **phishing** es una técnica de engaño normalmente enviada por correo electrónico, trata de engañar a su víctima para que haga lo que el atacante quiere(proporcionarle datos personales, hacer click en un enlace, escribir una contraseña o aceptar un pago).\
Es **Ingeniería Social**, arte de manipular a la gente y no a las máquinas. Hacer que un sistema falle es en ocasiones más difícil que lo haga una persona.

{{< figure src="Capturas/01_Phishing.png" alt="Phishing" caption="Correo Phishing Recibido." >}}


## Tarea
### ¿De qué se aprovecha?
Un correo de phishing convincente no se apoya en la tecnología, sino en **palancas psicológicas** que funcionan con casi cualquier persona.

| Palanca | Cómo la usa el correo | Por qué funciona |
|---|---|---|
| **Autoridad** | Dice venir de la propia empresa del lector | Tendemos a obedecer lo que parece venir de alguien con poder sobre nosotros |
| **Recompensa** | Ofrece una jugosa recompensa | Un regalo hace que bajemos la guardia |
| **Urgencia** | Hay que actuar ya, antes de que la oferta desaparezca | La presión de tiempo hace que reaccionemos en lugar de pararnos a pensar |

Por separado, son más fáciles de detectar pero juntas, hasta un especialista puede hacer click. Quienes caen no son ingenuos, son humanos, el **phishing** está para que caigas.


### Las cinco señales de alerta
Las palancas psicológicas dejan huella, para suplantar a alguien, meter prisa y ofrecer un premio, el atacante tiene que hacer trampas en algún punto. Ahí es donde hay que buscar.

| Señal | Qué comprobar | Ejemplo |
|---|---|---|
| **Remitente real frente al nombre visible** | El nombre que aparece lo elige el remitente; lo que importa es la dirección real que hay detrás | Se muestra *TBFC HR*, pero la dirección es de un desconocido |
| **Dominios parecidos** | Dominios registrados para parecerse al legítimo a simple vista | `wareville.thm` frente a `wareviIle.thm` (una `I` mayúscula en lugar de una `l`), `wareville-hr.thm` o `warevile.thm` |
| **Enlaces enmascarados** | El texto del enlace no tiene por qué coincidir con el destino que dice ser | Un botón puede llevar a cualquier sitio |
| **Urgencia y presión** | Las organizaciones reales casi nunca exigen actuar en minutos | "Actúa hoy o perderás tu regalo" |
| **Saludos genéricos** | Un saludo impersonal suele indicar un envío masivo | "Estimado cliente" en lugar de tu nombre |

> **Mito:** Las faltas de ortografía delatan una estafa. Hoy en día los atacantes usan IA para escribir mensajes impecables y personalizados, así que una buena redacción tampoco es prueba de que un correo sea seguro.


### Comprobar un enlace sin hacer clic
El hábito más útil es ver adónde lleva un enlace sin visitarlo:

- **En el ordenador:** pasar el ratón por encima del enlace y consultar la dirección que aparece en la esquina inferior del navegador.
- **En el móvil:** mantener pulsado el enlace para ver la dirección en una ventana emergente.

Si el dominio no coincide con lo que dice ser, no acceder. Y si la petición es inesperada, **confírmala por otro canal**, llamando a un número que ya conocemos, nunca al del propio mensaje.


### Método de verificación: origen, destino y petición
El orden en que se revisa un correo sospechoso sirve para cualquier mensaje, en cualquier bandeja y en cualquier dispositivo:

1. **Verificar el origen:** leer la dirección de correo del remitente antes de fiarse del nombre y buscar dominios parecidos.
2. **Verificar el destino:** previsualizar los enlaces antes de pulsarlos.
3. **Verificar la petición:** tratar la urgencia como un motivo para frenar, no correr y confirmar por otro canal.

{{< figure src="Capturas/02_Phishing.png" alt="Reto-Phishing" caption="Tarea Phishing finalizada THM." >}}


## Conclusiones
- **El phishing ataca personas, no sistemas.** No hace falta romper ninguna protección técnica si se consigue que alguien entregue sus credenciales voluntariamente. Por eso sigue siendo una de las principales vías de entrada en los incidentes de seguridad.
- **Palancas psicológicas, la clave del engaño.** Autoridad, recompensa y urgencia funcionan porque explotan reacciones humanas normales. Reconocerlas convierte el impulso de actuar rápido en una señal para pensar.
- **Siempre queda alguna huella.** Por muy convincente que sea un correo, el atacante tiene que hacer "trampas" en algún punto: el remitente real, el dominio o el destino del enlace... Si falla una sola señal podemos descartarlo.
- **La buena redacción ya no es garantía.** Con la IA ahora los correos de **phishing** pueden ser aún más sofisticados y personalizados, debemos verificar (direcciones, dominios y enlaces) y no en la forma del mensaje.
- **Método, luego intuición.** Verificar el origen, el destino y la petición, siempre en ese orden, funciona con cualquier correo y en cualquier dispositivo, y no depende de tener buen ojo.
- **Complementa a las contraseñas, no las sustituye.** Como vimos [ayer](../dia-02/), una contraseña robusta y un gestor no sirven de nada si se escriben en una web falsificada. La defensa completa combina contraseñas únicas, doble factor (mejor si es resistente al phishing, como las llaves físicas o las *passkeys*) y saber reconocer el engaño.
- **En un SOC**. Los correos reportados son frecuentes. Si se confirma el **phishing**, se bloquea tanto el remitente como el dominio, se busca si otros empleados recibieron el mismo correo y si alguien hizo click, se restablecen sus credenciales. Por eso es tan importante que los usuarios **reporten** los correos sospechosos en lugar de simplemente borrarlos.

