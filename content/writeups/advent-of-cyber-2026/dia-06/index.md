---
title: "Día 6: hLLM Alone - IA y modelos de lenguaje en ciberseguridad"
date: 2026-12-06
draft: false
summary: "Cómo se genera texto un modelo de lenguaje (LLM), como se usa para crear phishing personalizado y cómo se puede usar para analizar correos e investigar amenazas."
area: "Advent of Cyber 2026"
plataforma: "TryHackMe"
dificultad: "Fácil"
tags: ["IA", "LLM", "Phishing", "Análisis de correo"]
herramientas: ["AIDE"]
---


## Tema del día
El phishing revisado anteriormente tenía cientos de correos, cada uno personalizado con el nombre, el cargo y el responsable de cada empleado y todos fueron enviados en una sola mañana. Escribir uno convincente es difícil, escribir cientos de calidad y personalizados no lo hace una persona. Lo hace un **LLM** (*Large Language Model*).

El reto explica cómo funcionan estos modelos y muestra las dos caras de la misma tecnología, la usada por el atacante para generar phishing a gran escala y la de un analista para defenderse.


## Tarea
### Cómo genera texto un LLM
Funciona como el autocompletado del móvil, pero a una escala enorme. Si escribes "Feliz", el teclado sugiere "Navidad": no te lee la mente, sino que predice qué palabra suele venir después. Un LLM hace lo mismo tras entrenarse con miles de millones de frases, y por eso sabe cómo suena un correo de Recursos Humanos o cómo se despide un comunicado de empresa.

Cuando el atacante le dio a la IA el nombre y el cargo de cada empleado, el modelo no *entendió* nada: **predijo** el texto más probable. El correo sonaba a un equipo de RR. HH. real porque está construido a partir de correos de RR. HH. reales.

### Predicción del siguiente token
El término técnico es **predicción del siguiente token** (*next-token prediction*). Un **token** es aproximadamente una palabra: las palabras cortas y comunes a veces comparten token y las largas pueden dividirse en dos o tres.

El proceso se repite en bucle:

1. El modelo lee todo el texto escrito hasta ese momento.
2. Elige el token más probable a continuación.
3. Lo añade al texto.
4. Vuelve al paso 1, hasta completar el mensaje.


### El transformer
Los LLM actuales se basan en una arquitectura llamada **transformer**. A diferencia de los sistemas anteriores, que leían el texto palabra a palabra de izquierda a derecha, el transformer analiza **todo el texto a la vez** y relaciona cada palabra con todas las demás. Por eso cada correo del phishing era coherente de principio a fin, con el nombre, el cargo y el responsable bien colocados en todo el mensaje.

ChatGPT, Claude, Copilot o Gemini funcionan con esta misma tecnología.

### Probando un LLM: ELF
ELF (*Everyday Language Friend*) es un asistente basado en la misma tecnología que generó la campaña de phishing.

```
Write a short out-of-office message for the Christmas period.
```

Lo que escribe no se distingue de un mensaje redactado por una persona: frases completas, naturales y con la estructura habitual de un correo profesional.

(Captura de la respuesta de ELF)


#### Las alucinaciones
Como el modelo predice texto probable en lugar de consultar datos, puede generar algo que **suena correcto pero es falso**: un teléfono que no existe, una política que nunca se escribió o una estadística inventada. Esto se llama **alucinación**, y no es un fallo que se vaya a corregir, sino una consecuencia de cómo funciona la tecnología. **Que una respuesta sea fluida y segura no significa que sea cierta.**


### La IA como herramienta de defensa: AIDE
AIDE (*AI Investigation and Detection Engine*) es un asistente configurado para tareas de seguridad. El reto lo usa para dos tareas habituales de un analista.


#### Análisis de un correo de phishing
Primero se le explica qué se quiere y luego se le pasa el correo:

```
I will send you an email. Analyse whether it is phishing and explain why.
```

El correo analizado es el que envió a todo Wareville de vacaciones:

```
From: townhall@warevile[.]thm
To: sarah@wareville.thm
Subject: 🎄 You've Earned It: A Fully Paid December Off!
...
please click the link below before this Friday:
  hxxps://tbfc-holiday-2026[.]thm/confirm
```

(Captura del análisis de AIDE)

Las señales que detecta son las mismas que vimos en el [día 3](../dia-03/):

| Señal | En este correo |
|---|---|
| **Dominio parecido** | `warevile.thm` en lugar de `wareville.thm` (le falta una `l`) |
| **Enlace sospechoso** | Lleva a un dominio que no tiene nada que ver con el ayuntamiento |
| **Recompensa** | Todo diciembre libre y pagado, más un regalo |
| **Urgencia** | Hay que confirmarlo "antes de este viernes" |

Este correo es sencillo, pero los LLM bien entrenados también detectan correos mucho más elaborados, y lo hacen mucho más rápido que una persona. Los equipos de seguridad los usan para automatizar el análisis de miles de correos, eventos y scripts cada día.


#### Investigación en varios pasos
Para proteger el puerto de Wareville sin conocer el tema, en lugar de preguntar directamente cómo protegerlo se avanza de lo general a lo concreto:

1. **¿Qué es el puerto de Wareville?** Para entender cómo funciona.
2. **¿Qué servicios son más críticos de proteger?** Para saber qué priorizar.
3. **¿Cómo podría un atacante aprovechar cada uno?** Para saber a qué prepararse.

(Captura de la conversación)

Ir paso a paso tiene una ventaja: al entender primero el contexto, **es más fácil guiar al modelo y detectar si se inventa algo**. Confiar ciegamente en la IA sin conocer el tema es muy arriesgado.


### ¿De dónde saca la información?
- **Entrenamiento:** millones de documentos sobre todo tipo de temas, incluidos correos maliciosos.
- **Búsqueda en Internet:** algunos modelos buscan información actualizada antes de responder.
- **Conexión con aplicaciones:** pueden integrarse con Google Drive, Gmail, Teams y otras herramientas para consultar información interna de la empresa (en ChatGPT se llaman *Apps* y en Claude, *Connectors*).


## Conclusiones
- **La IA ha cambiado la escala del phishing.** Antes un correo personalizado exigía tiempo y esfuerzo para cada víctima, ahora un atacante puede generar cientos de mensajes creíbles y adaptados a cada persona en minutos. Junto con el reconocimiento OSINT del [día 5](../dia-05/), es exactamente lo que vació Wareville: primero se recopilan los datos y después la IA escribe los correos.
- **Un LLM no entiende, predice.** Genera cada palabra como la más probable según lo que ha leído antes. Por eso escribe textos fluidos y naturales, y por eso mismo puede inventarse datos con total seguridad. Que una respuesta suene bien no significa que sea cierta.
- **La buena redacción ya no delata nada.** Con la IA, los correos de phishing pueden ser impecables y estar perfectamente personalizados, así que hay que fijarse en lo que se puede verificar (el dominio, el enlace y la petición), como vimos en el [día 3](../dia-03/).
- **La misma tecnología sirve para defenderse.** Un LLM analiza un correo sospechoso en segundos y puede automatizar el triaje de miles de alertas, correos o scripts. Para un SOC, que recibe muchos más eventos de los que una persona puede revisar, es una ayuda enorme.
- **La calidad de la respuesta depende de cómo se pregunta.** Avanzar paso a paso (primero entender el contexto, luego qué priorizar y por último cómo protegerlo) da respuestas más útiles que una pregunta directa, y permite detectar si el modelo se inventa algo. En el reto, el propio asistente pedía datos concretos (el modelo del sensor y la herramienta disponible) antes de recomendar nada.
- **La IA ayuda, pero no sustituye el criterio del analista.** Hay que conocer el tema lo suficiente para validar lo que dice, y tener cuidado con lo que se le pasa: un correo con datos de clientes o información interna de la empresa no debería pegarse en un chatbot público. En un entorno profesional se usan herramientas aprobadas por la empresa y que no guarden ni reutilicen esos datos.

