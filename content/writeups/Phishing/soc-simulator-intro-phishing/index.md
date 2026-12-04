---
title: "SOC Simulator: Introduction to Phishing"
date: 2026-12-04
draft: false
summary: "Primer contacto con el SOC Simulator de TryHackMe: cómo llegan las alertas, cómo se investigan y cómo se documenta cada caso."
plataforma: "TryHackMe · SOC Simulator"
dificultad: "Fácil"
tags: ["SOC Simulator", "Phishing", "Triaje de alertas", "SIEM"]
herramientas: ["SIEM"]
---

## ¿Qué es el SOC Simulator?
SOC Simulator es un entorno de **TryHackMe** que simula el puesto de un **analista SOC**. En lugar de seguir unas instrucciones y responder preguntas van llegando alertas a una cola en tiempo real y hay que investigarlas, decidir si son reales o no y documentar cada caso recibido.

Además te permite elegir entre diferentes herramientas **SIEM** (*Splunk*, *Elastic* o *Sentinel*).
{{< figure src="../capturas/01-siem-splunk.png" alt="siem" caption="Panel de selección de **SIEM**." >}}

## El entorno de trabajo
Qué es cada parte del panel y para qué se usa.

| Sección | Para qué sirve |
|---|---|
| **Dashboard** | Vista general del turno: alertas pendientes, cerradas y métricas |
| **Alert queue** | Cola de alertas por atender, con su severidad, tipo, fecha y estado |
| **SIEM** | Buscador de logs (correo, firewall, etc.). Es donde se busca el contexto que la alerta no da por sí sola, por ejemplo si alguien llegó a acceder a una URL |
| **TryDetectThis** | Herramienta para analizar la reputación de URLs, IPs y archivos, al estilo de VirusTotal |
| **Documentation** | Información sobre la empresa simulada: su red, sus equipos y sus usuarios. Sirve para saber qué es normal en ese entorno |
| **Playbooks** | Procedimientos a seguir para cada tipo de alerta: qué comprobar y en qué orden. Cada alerta enlaza a su playbook |

| **Case reports** | Informes de caso redactados al cerrar cada alerta, con el veredicto, las evidencias y las acciones recomendadas |


{{< figure src="../capturas/02-siem.png" alt="siem" caption="Panel general." >}}

## El ciclo de vida de una alerta
Los pasos que sigue cada alerta, en orden:

1. **Asignación:** el analista se asigna la alerta de la cola.
{{< figure src="../capturas/03-primera-alerta.png" alt="alerta1" caption="Desde aquí podemos asignarnos la alerta para su posterior investigación." >}} </br>

2. **Investigación:** revisar los datos de la alerta y buscar el **contexto**.
{{< figure src="../capturas/04-descripcion-alerta.png" alt="desc-alerta" caption="Información de la alerta." >}} </br>

3. **Clasificación:** *Verdadero positivo* o Falso *positivo*.
{{< figure src="../capturas/true-positive-false-negative.png" alt="vp-fp" caption="Elegimos si es **Verdadero Positivo** o **Falso Positivo**" >}} </br>

4. **Escalada:** se decide si es necesario una investigación más profunda.

5. **Informe de caso:** documentar el veredicto y las evidencias.
{{< figure src="../capturas/incident-report.png" alt="informe-escalada" caption="Escribimos el **informe del caso** y si necesita **escalada**." >}} </br>


## Verdadero positivo, falso positivo y escalada
- **Verdadero positivo:** la alerta ha detectado una actividad maliciosa real. Por ejemplo, un correo que suplanta a Google con un dominio falso para robar credenciales de los usuarios.
- **Falso positivo:** la regla de detección ha saltado, pero la actividad es legítima. Por ejemplo, un correo con un enlace externo que resulta ser de un proveedor de la propia empresa. La mayoría de las alertas en un **SOC** son así, es importante cerrarlas correctamente y con una justificación sólida, es tan importante como detectar las reales.
- **Cuándo escalar y cuándo no:** lo que decide no es si es **malicioso**, sino si tiene impacto. Un **phishing** puede llegar a un buzón pero si no hay interacción se cierra con las acciones de remediación. Si el usuario hizo click y la conexión se permite las credenciales pueden estar comprometidas y se necesita una investigación más detallada.

> Al principio creía que cuando un correo era **claramente phishing** no hacía falta escalarlo pero al comprobar los logs del **firewall** descubrí que el usuario había hecho click en el enlace y que la conexión se había permitido así que era necesario escalar la incidencia para ver si había tenido más alcance del previsto.

{{< figure src="../capturas/true-positive_false-negative.png" alt="siem" caption="Decidimos si es **Verdadero Positivo** o **Falso Positivo**." >}}


## El informe de caso
Al cerrar cada alerta hay que redactar un informe de caso. Es lo que queda registrado para el resto del equipo, así que tiene que permitir entender **qué pasó, cómo se ha comprobado y qué hay que hacer** sin repetir la investigación.

| Campo | Qué se pone | Ejemplo |
|---|---|---|
| **Time of Activity** | Cronología de lo ocurrido: cada evento relevante con su fecha y hora | `12/01/2026 00:13:23` Correo de phishing entregado a `j.hall` |
| **List of Affected / Related Entities** | Los elementos de la empresa implicados: usuarios, correos, equipos e IPs internas | Destinatario: `j.garcia@thetrydaily.thm` |
| **Reason for Classifying** | Por qué es verdadero o falso positivo, apoyado en evidencias concretas | Falso positivo: un correo interno confirma que `hrconnex.thm` es el proveedor de RH y la URL sale limpia en TryDetectThis |
| **Reason for Escalating** | Por qué necesita o no una investigación más profunda. | El usuario hizo click y el firewall permitió la conexión a la página falsa, las credenciales pueden estar comprometidas. |
| **Recommended Remediation Actions** | Qué hacer para contener la amenaza y evitar que se repita | Restablecer la contraseña de `c.allen`, bloquear el dominio y buscar el correo en otros buzones |
| **List of Attack Indicators** | Los IOCs del atacante, siempre *defangeados* para que nadie los pulse por error | `no-reply@m1crosoftsupport[.]co`<br>`hxxps://m1crosoftsupport[.]co/login`<br>`45.148.10[.]131` |


## Metodología de triaje
Orden a seguir con cada alerta:
1. Leer la descripción de la alerta y ver qué pide.
2. Revisar remitente, dominio y enlaces.
3. Comprobar reputación de las URLs, IPs y archivos.
4. Buscar contexto en el **SIEM**, correos relacionados, conexiones de **firewall**.
5. Decidir con las evidencias obtenidas y documentar detalladamente.


## Qué he aprendido
- **La alerta es solo el inicio.** Lo que te hace decidir no suele ser la alerta, sino el contexto que se encuentra en el **SIEM**: un correo interno que confirmaba que un remitente era un proveedor legítimo, o un log del firewall que demostraba que un usuario había hecho clic.
- **Una URL limpia no cierra un caso y un correo malicioso tampoco.** La reputación orienta, pero los **logs** son los que muestran si alguien llegó a acceder y si la conexión se permitió.
- **Se relacionan los eventos por datos, no por horas.** Varias alertas ocurrieron en el mismo minuto y llegué a mezclar una conexión con el correo equivocado. Lo que une un evento con otro es la URL, el dominio o el usuario exactos.
- **El informe importa tanto como el veredicto.** Un informe tiene que permitir que otro analista entienda qué ha pasado, ver las comprobaciones realizadas y qué hay que hacer exactamente sin revisar la alerta.
---

Siguiente: [Phishing Unfolding: triaje de alertas](../phishing-unfolding/)

