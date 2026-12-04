---
title: "Día 2: Key Under the Mat - Seguridad de contraseñas"
date: 2026-12-02
draft: false
summary: "Contraseñas débiles, cómo se atacan y cómo defenderlas con contraseñas robustas, un gestor de contraseñas y el doble factor (MFA)."
area: "Advent of Cyber 2026"
plataforma: "TryHackMe"
dificultad: "Fácil"
tags: ["Advent of Cyber", "TryHackMe", "Autenticación", "MFA"]
herramientas: []
---


## Tema del día
El reto quiere que repasemos las politicas de seguridad de las contraseñas y todo lo relacionado con ellas, robustez, fiabilidad, doble factor, privacidad, gestores de contraseñas...


## Tarea
La naturaleza humana nos hace buscar la comodidad, debido a esto cometemos fallos en nuestra vida online.\
Buscamos el uso de patrones para que nos resulte más fácil recordar nuestras credenciales, el uso de **contraseñas simples**(123456), guardarlas en **archivos sin cifrar** en nuestro escritorio, usar palabras que existen en el **diccionario**,
usar **datos personales** y **reusarlas** en cada plataforma en la que nos registramos.

### ¿Que hace qué una contraseña sea débil?
| Contraseña | Por qué es débil |
|---|---|
| `12345678` | Patrón numérico simple. |
| `contraseña` | Palabra del diccionario tal cual y muy común, está en la lista de cualquier diccionario de los atacantes. |
| `Alba1997` | Combina nombre y año de nacimiento, se adivina fácilmente con datos de redes sociales. |
| `qwerty` | Sigue el orden de las teclas del teclado es un patrón muy conocido y se descifra al instante. |
| `Tobi99` | Nombre de una mascota más un número, combina información personal y poca longitud. |


### ¿Como consiguen los atacantes nuestros credenciales?
#### Métodos:
| Tipo de ataque | Cómo funciona | De qué se aprovecha |
|---|---|---|
| Fuerza bruta (**Brute Force**) | Prueba todas las combinaciones de caracteres posibles | Contraseñas cortas y con poca variedad de caracteres |
| Ataque de diccionario (**Dictionary Attack**) | Prueba una lista ya preparada de palabras comunes, frases y contraseñas filtradas | Palabras del diccionario, sustituciones como `a` → `@` y otros patrones predecibles |
| Relleno de credenciales (**Credential Stuffing**) | Reutiliza usuarios y contraseñas robados en servicios distintos | Reutilizar la misma contraseña en varias cuentas |


### Construyendo una contraseña fuerte.
Nuestro objetivo es tener una contraseña fuerte pero, ¿qué tenemos que tener en cuenta?

- **Longitud**. Una contraseña segura tiene que tener ciertos caracteres, lo recomendable actualmente son `16` (anteriormente `8`).
- **Complejidad**. Debe tener cierta dificultad para que no sea fácil de averiguar. Se recomienda usar mayúsculas, minúsculas, números y valores especiales(`€`, `@`, `%`, `&`)... 
- **Unicidad**. Una plataforma, una contraseña. Reutilizar nuestros *credenciales* nos ahce vulnerables al *credential stuffing*.

**Ejemplo de una contraseña fuerte:** `NvU9bYdYBb#kYzjcUXYJ*DU58`


### Solucionando el problema de reutilización y memorización de contraseñas.

Para solucionar estos problemas tenemos los **gestores de contraseñas**.

#### Gestor de contraseñas

Un gestor de contraseñas es una **caja fuerte cifrada**. Genera una contraseña única y aleatoria para cada cuenta y la guarda. Solo hay que recordar una, la **contraseña maestra**, muchos gestores de contraseñas tienen funcionalidades extra como: rellenar los inicios de sesión, crear alias, identidades y en algunos casos nos avisa si alguna aparece en una filtración.

Hay dos tipos:

| Tipo | Dónde se guarda | Ejemplos |
|---|---|---|
| En la nube | Cifradas en los servidores del proveedor, se sincronizan entre dispositivos | [Proton Pass](https://proton.me/pass), [1Password](https://1password.com/), [Bitwarden](https://bitwarden.com/) |
| Local | En un archivo cifrado en tu equipo | [KeePass](https://keepass.info/) |


### Autenticación multifactor (MFA)

Incluso una contraseña perfecta tiene un punto débil, es *algo que sabes*, y todo lo que se sabe se puede robar. Si se escribe en una web falsa que imita a la real (**phishing**), el atacante la obtiene sin importar lo compleja que sea.

La **autenticación multifactor** lo soluciona, nos pide demostrar nuestra identidad con dos o más factores distintos.

| Factor | Qué es | Ejemplos |
|---|---|---|
| Algo que sabes | Información que solo conoces tú | Contraseña, PIN |
| Algo que tienes | Un objeto físico en tu poder | Móvil, app de autenticación, llave de seguridad |
| Algo que eres | Un rasgo biométrico | Huella dactilar, reconocimiento facial |

Si un atacante compromete uno, sigue sin poder entrar porque le faltan los demás.

No todos los segundos factores protegen igual. De menos a más seguro:
1. **SMS:** Vulnerable al duplicado de SIM (*SIM swapping*).
2. **App de autenticación** (*códigos temporales, TOTP*): más segura, aunque el código se puede robar si se introduce en una web falsa.
3. **Llave de seguridad física** (*FIDO2/passkeys*): la más robusta, porque solo funciona en la web legítima y resiste el **phishing**.


## Conclusiones
- **El eslabón más débil (la comodidad).** Las contraseñas débiles no se deben a la falta de conocimiento, sino a la tendencia de utilizar patrones, datos personales y la misma clave en todo. Los atacantes adaptan sus diccionarios a estos hábitos.
- **Una contraseña robusta (larga, impredecible y única).** La longitud es lo que más dificulta un ataque de fuerza bruta, la ausencia de palabras y datos personales anula los ataques de diccionario y no reutilizarla neutraliza el *credential stuffing*. Las tresson necesarias, fallar en una puede mermar la fortaleza de nuestra contraseña.
- **El gestor de contraseñas resuelve el problema de fondo.** Es imposible memorizar todas nuestras contraseñas si cumplen estos requisitos. Con un gestor solo necesitamos una contraseña maestra, el resto las genera y las guarda su sistema.
- **El doble factor (2FA) es la red de seguridad.** Aunque una contraseña se filtre o se adivine, sin el segundo factor el atacante no puede entrar. Es la medida que más riesgo elimina con menos esfuerzo.
- **Ninguna de estas medidas protege frente al phishing.** Si el propio usuario introduce su contraseña en una web falsa, se la está entregando al atacante. Por eso la seguridad de las contraseñas tiene que ir acompañada de saber reconocer un engaño. 
- **En un SOC**, Conocer estos patrones nos ayudan a detectarlos: muchos inicios de sesión fallidos desde un mismo origen (*fuerza bruta*), pocos intentos contra muchas cuentas (*password spraying*) o accesos correctos desde ubicaciones inusuales justo después de una filtración (*credential stuffing*).



Importancia de una contraseña robusta, un gestor de contraseñas y del doble factor
Esto no soluciona el Phishing (link a la siguiente práctica).
