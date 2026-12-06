---
title: "Día 5: Open House - OSINT y Reconocimiento"
date: 2026-12-05
draft: false
summary: "OSINT"
area: "Advent of Cyber 2026"
plataforma: "TryHackMe"
dificultad: "Fácil"
tags: ["Advent of Cyber", "TryHackMe", "OSINT", ""]
herramientas: ["Exiftool", "Firefox"]
---

## Tema del día
Un buen atacante investiga antes del ataque. Lo que necesita para escribir un buen phishing está publicado y al alcance de cualquiera: nombres, cargos, correos, cuentas en redes sociales...

**OSINT** (*Open Source Intelligence*): se basa obtener información a partir de fuentes públicas. Consultar un perfil público o la página de empleados de una empresa es **OSINT**. Y es legal, no te saltas la protección ni infringes ninguna ley.

El reto está relacionado con el [día 3](../dia-03/). Los correos de **phishing** eran más creíbles porque los atacantes habían investigado anteriormente.


## Tarea
### Investigación de la web
Las páginas web de las empresasa suelen tener información sobre sus trabajadores en apartados específicos (*Nuestro Equipo*, *Sobre Nosotros*)...
De estos apartados podemos aprender bastante sobre la estructura de la empresa o de los individuos si cruzamos los datos con otros en redes sociales.

{{< figure src="info-correos.png" alt="sobre-nosotros" caption="Página sobre nosotros de la empresa." >}}


### Archivo robots.txt
Es un archivo de texto plano ubicado en un dominio de un sitio web que funciona como guía para los *rastreadores* de los motores de búsqueda y sistemas de IA, les indica qué URLs pueden visitar y cuáles no.

- **Cualquiera puede leerlo**, solo hay que visitarlo.
- **"No indexar".**  Esto no significa que no se puede entrar, simplemente es una petición a los rastreadores, no una medida de protección.

{{< figure src="robots-file.png" alt="robots" caption="Archivo robots.txt ." >}}


### Los metadatos del documento
En la página oculta que hemos visto en el archivo **robots.txt** (*/archive/*) había un PDF con un informe anual. Todos los archivos guardan información sobre sí mismos que no se ve al abrirlos: los **metadatos**. Una foto puede guardar la cámara, la fecha y hasta la ubicación GPS en la que se ha realizado, en un documento, guarda el programa con el que se hizo y el usuario que lo ha creado.

{{< figure src="archive-pdf.png" alt="informe-pdf" caption="Informe anual." >}}

> Para obtener el archivo hemos usano **wget**. </br> **Estructura del comando**: "wget https://IP_objetivo/archive/nombre_archivo".

Se leen con **ExifTool**:

```bash
exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
```

{{< figure src="exiftool.png" alt="informe-pdf" caption="Analizando el PDF con exiftool." >}}

| Campo | Qué revela |
|---|---|
| `Creator` / `Producer` | Programa con el que se crea (Microsoft Word) |
| `Create Date` | Cuándo se ha creado |
| `Author` | El **usuario** de quien lo ha escrito |
| `File Size`| El tamaño del archivo |


## Conclusiones
- **Un ataque empieza antes de lo que creemos.** La fase de reconocimiento es silenciosa, el atacante solo lee información pública, no toca ningún sistema y no deja rastro en los logs del sistema. 
- **Un dato suelto parece inofensivo, muchos, no.** Una página de empleados, un archivo robots.txt, un PDF y una biografía no revelan nada por separado. Combinados, proporcionan lol necesario para escribir un correo personalizado a una persona concreta: con datos como: nombre, cargo, correo, usuario y datos personales.
- **No enlazar una página no es ocultarla.** robots.txt es una petición a los buscadores, no una medida de seguridad, y además señala exactamente lo que no se quiere que se vea. Lo que no deba ser público tiene que protegerse con autenticación o directamente no publicarse.
- **La importancia de los metadatos.** Los documentos guardan el usuario de quien los creó, el programa y las fechas y nadie los revisa antes de publicarlos. Se pueden limpiar fácilmente, con `exiftool -all= archivo.pdf`.
- **Reutilizar un nombre de usuario relaciona identidades.** Igual que reutilizar contraseñas facilita el *credential stuffing* ([día 2](../dia-02/)), usar el mismo usuario en todas partes permite a un atacante seguir tu pista en diferentes lugares
- **Para una empresa, la defensa empieza por mirarse como lo haría un atacante:** revisar periódicamente su información publica (webs, documentos, redes sociales), limitar los datos de empleados que se exponen, limpiar los metadatos y formar a la plantilla en ciberseguridad, porque el resultado de este reconocimiento es el phishing dirigido que vimos en el [día 3](../dia-03/).

