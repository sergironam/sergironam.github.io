---
title: "Título del análisis"
date: {{ .Date }}
draft: true
summary: "Una o dos frases: qué correo o escenario se analiza y cuál es el veredicto."
plataforma: ""
dificultad: ""
tags: ["Phishing", "Análisis de correo"]
herramientas: []
mitre: []
---


## Resumen
Veredicto (malicioso / legítimo), tipo de ataque y nivel de riesgo, en dos o tres líneas.


## Contexto
Qué entidad suplanta el correo y qué pretende conseguir el atacante.


## Análisis de cabeceras
| Campo | Valor | Observación |
|---|---|---|
| From |  |  |
| Reply-To |  |  |
| Return-Path |  |  |
| IP de origen |  |  |
| SPF / DKIM / DMARC |  |  |


## Análisis del cuerpo
Técnicas de ingeniería social (autoridad, urgencia, recompensa), saludos genéricos, enlaces engañosos…


## Análisis de enlaces y adjuntos
Resultados de URLscan.io, VirusTotal, Any.Run…


## Indicadores de compromiso (IOCs)
| Tipo | Valor (defangeado) | Contexto |
|---|---|---|
| Dominio | `ejemplo[.]com` |  |
| URL | `hxxps://ejemplo[.]com/login` |  |
| IP |  |  |
| Hash (SHA256) |  |  |


## Mapeo MITRE ATT&CK
| Táctica | Técnica | ID |
|---|---|---|
| Acceso inicial | Phishing con enlace | T1566.002 |


## Respuesta y recomendaciones
Qué haría en una empresa: bloqueos, búsqueda de otros destinatarios, restablecimiento de credenciales, aviso a los usuarios…

## Conclusiones

