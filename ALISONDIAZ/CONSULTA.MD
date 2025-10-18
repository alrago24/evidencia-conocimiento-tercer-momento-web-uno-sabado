# Cuestionario: Asincronismo y Consumo de APIs en JavaScript

### Pregunta 1: El Call Stack

* **1.1.** ¿Qué es el **Call Stack** en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.
* **1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

**[ESPACIO PARA TU RESPUESTA 1]**
* **1.1.** El Call Stack (pila de llamadas) es una estructura de datos que utiliza JavaScript para gestionar la ejecución de funciones, funcionando según el principio "último en entrar, primero en salir" (LIFO). Cuando se llama a una función, su contexto se añade al final de la pila; cuando la función termina, se elimina de la pila, permitiendo al motor de JavaScript saber a qué función debe regresar. Dado que JavaScript tiene un solo hilo de ejecución, solo puede manejar una función a la vez, por lo que la pila de llamadas es fundamental para el orden de la ejecución.Si una función se llama a sí misma recursivamente sin una condición de salida, o si se encadenan demasiadas llamadas, la pila puede superar su tamaño máximo, lo que genera un error de "desbordamiento de pila" (stack overflow).

Analogía: Pila de platos para lavar.

Imagina que estás lavando platos en la cocina.
Cada vez que alguien termina de comer, coloca su plato encima de los demás en una pila.

El último plato que se coloca es el primero que se lava (LIFO: Last In, First Out).

No puedes lavar un plato del fondo sin antes quitar los de arriba.

En JavaScript:

Cada plato = una función.

La pila de platos = el Call Stack.

Cuando una función se ejecuta, se apila arriba.

Cuando termina, se retira de la pila.

* **1.2.**
El error Maximum call stack size exceeded significa que se ha superado el límite de la pila de llamadas, generalmente porque una función se llama a sí misma de forma repetida e infinita (recursión infinita).

Codigo:
function cicloInfinito() {
  cicloInfinito(); // La función se llama a sí misma sin condición de salida
};

cicloInfinito();

------

### Pregunta 2: Los Callbacks

* **2.1.** ¿Qué es un **"callback"** en JavaScript? Explica con tus propias palabras para qué se utilizaban principalmente en el contexto asíncrono.
* **2.2.** Investiga en internet sobre el término **"Callback Hell"** o **"Pyramid of Doom"**. Pega un ejemplo de código que lo ilustre y explica por qué esa estructura es problemática para la legibilidad y el mantenimiento del código a largo plazo.

**[ESPACIO PARA TU RESPUESTA 2]**

* **2.1.**
Una función de callback es una función que se pasa a otra función como un argumento, que luego se invoca dentro de la función externa para completar algún tipo de rutina o acción.
Por lo que leí se usaban y se usan para ejecutar una función o tarea despues de cierto tiempo(Temporizadores) o para que un código siguiera ejecutandose mientras algo tardaba en completarse. un ejemplo podría ser en las funciones en una empresa. Si necesito entregar un informe que depende de otra la respuesta de otra área sigo realizando mis funciones y una vez tenga la respuesta de otra área retomo el informe y lo entrego.

* **2.2.**
Callback Hell (el “infierno de los callbacks”) es un término que se usa en JavaScript para describir una situación en la que los callbacks están anidados unos dentro de otros de forma excesiva, lo que hace que el código sea:

difícil de leer, complicado de mantener, y propenso a errores.

hacerTarea1(function(resultado1) {
  hacerTarea2(resultado1, function(resultado2) {
    hacerTarea3(resultado2, function(resultado3) {
      hacerTarea4(resultado3, function(resultado4) {
        console.log("¡Por fin terminamos!");
      });
    });
  });
});

Esto genera una “pirámide de la perdición” un código que crece hacia la derecha y se vuelve muy difícil de entender. Al anidar tantas funciones se vuelve muy complejo el mantenimiento del mismo y por ende muy dificil de entender al momento de tener que generar un cambio o una actualización en el proyecto.

------

### Pregunta 3: El Mundo de las APIs

* **3.1.** ¿Qué es una **API** ? Explícalo de forma sencilla, como si se lo estuvieras explicando a alguien que no es programador.
* **3.2.** ¿Qué es una **API REST**? Describe brevemente sus características principales o principios.
* **3.3.** ¿Qué es un **Endpoint**? En el contexto de la API de Rick and Morty (`https://rickandmortyapi.com/api/character/2`), ¿qué parte de la URL representa el endpoint y qué información específica esperarías obtener de él?
* **3.4.** ¿Para qué sirve una herramienta como **Postman** o **Thunder Client** (la extensión de VS Code)? Describe su función principal en el desarrollo de software.
* **3.5. Códigos de Estado HTTP:** Investiga y explica qué representa cada una de las siguientes familias de códigos de estado. Para cada familia, menciona al menos un ejemplo de código específico y lo que significa. 🆕
    * **Codigos (100-199):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (200-299):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (300-399):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (400-499):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (500-599):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**[ESPACIO PARA TU RESPUESTA 3]**
* **3.1.**
API significa Application Programming Interface o Interfaz de Programación de Aplicaciones.
En palabras simples, una API es un conjunto de reglas y herramientas que permite que diferentes programas o sistemas se comuniquen entre sí.
Para entenderlo de forma sencilla es el enlace entre una solicitud(cliente) y una respuesta(Servidor). Un ejemplo sería como cuando pedimos un domicilio. Nosotros somos los clientes, la tienda sería el Servidor y el domiciliario seía el API que es el que genera la conexión entre las dos partes.

* **3.2.**
Una API REST (o RESTful API) es un tipo de API que sigue un conjunto de principios y reglas llamadas REST (Representational State Transfer) para permitir la comunicación entre sistemas a través de Internet, normalmente usando HTTP.
Una API REST permite que una aplicación pida o envíe información a otra usando URLs (direcciones web) y los métodos HTTP estándar como:

GET → Obtener datos
POST → Enviar nuevos datos
PUT → Actualizar datos existentes
DELETE → Eliminar datos

Características principales o principios:
**Basada en recursos**
*Todo en una API REST se trata como un recurso (por ejemplo: usuarios, productos, pedidos). - *Cada recurso tiene su propio identificador único (URL)
**Uso de métodos HTTP estándar**
*GET → Leer datos - * POST → Crear datos - * PUT / PATCH → Actualizar datos - * DELETE → Eliminar datos
**Sin estado (Stateless)**
*Cada petición que el cliente hace al servidor es independiente. - * El servidor no guarda información de peticiones anteriores; todo lo que necesita saber llega en la misma solicitud.
**Representaciones múltiples**
Los datos pueden enviarse o recibirse en diferentes formatos, aunque el más común es JSON (también puede ser XML, HTML, etc.).
**Uso de URIs uniformes**
Cada recurso tiene una dirección única (URI) que lo identifica de manera clara y predecible.
Ejemplo: /usuarios, /usuarios/1, /productos/15
**Interfaz uniforme (Uniform Interface)**
*Todas las APIs REST deben comportarse de manera consistente. - *Esto facilita que diferentes aplicaciones puedan comunicarse sin problemas.
**Arquitectura cliente-servidor**
* El cliente (por ejemplo, una app o navegador) y el servidor están separados. - * El cliente solo se encarga de mostrar la información, y el servidor de procesarla y devolverla.
**Caché**
Las respuestas del servidor pueden almacenarse temporalmente para evitar pedir los mismos datos varias veces, lo que mejora el rendimiento.

**3.3.**
En una API, un endpoint es simplemente una dirección (URL) a la que el cliente puede enviar una solicitud para acceder o manipular un recurso.
Un endpoint es como una puerta específica dentro de una API que te permite hacer algo concreto —por ejemplo, obtener una lista de usuarios, crear un pedido o eliminar un producto.
**Endpoint:** /api/character/2
**Información esperada:** todos los datos del personaje con ID 2

* **3.4.**
Tanto Postman como Thunder Client (la extensión de VS Code) sirven principalmente para probar, analizar y desarrollar APIs de manera práctica y visual —sin necesidad de escribir código desde cero.
Son clientes HTTP que te permiten enviar solicitudes (GET, POST, PUT, DELETE, etc.) a una API y ver las respuestas que devuelve el servidor.
Sirven para que los desarrolladores puedan asegurarse de que las APIs funcionan correctamente antes o durante la creación de una aplicación que las utilice.
**Pruebas de endpoints:**
Permiten enviar solicitudes HTTP (GET, POST, PUT, DELETE...) a una API y observar la respuesta real del servidor.
**Validación de datos:**
Ayudan a confirmar que la API devuelve la información esperada (formato correcto, código de estado adecuado, etc.).
**Depuración (debugging):**
Si una API falla o no responde como se espera, estas herramientas permiten detectar errores rápidamente.
**Integración entre equipos:**
Desarrolladores back-end (que crean la API) y front-end (que la usan) pueden probar y verificar el intercambio de datos sin depender directamente del otro.
**Documentación y automatización:**
Algunas (como Postman) permiten documentar las pruebas y automatizarlas, para mantener la calidad del sistema en el tiempo.

* **3.5. Códigos de Estado HTTP:**
* **Codigos (100-199):** Respuestas informativas. Indican que la solicitud fue recibida y el servidor sigue procesándola, pero aún no hay una respuesta definitiva.
Son mensajes temporales que informan al cliente que puede continuar con la solicitud o esperar una respuesta final.

* **Codigos (200-299):** Respuestas exitosas. Indican que la solicitud fue recibida, comprendida y procesada correctamente por el servidor.
El servidor cumplió con lo que se le pidió (ya sea devolver datos, crear un recurso, etc.).

* **Codigos (300-399):** Redirecciones. Indican que el recurso solicitado ha cambiado de ubicación o que el cliente debe realizar otra acción para completar la solicitud.
El cliente necesita seguir otra URL o realizar otra solicitud.

* **Codigos (400-499):** Errores del cliente. Indican que la solicitud enviada por el cliente tiene un problema (por ejemplo, está mal escrita o no tiene permisos).
El servidor recibió la solicitud, pero no puede procesarla porque el error viene del lado del cliente.

* **Codigos (500-599):** Errores del servidor. Indican que el servidor falló al procesar una solicitud válida debido a un error interno.
El problema no está en el cliente, sino en el servidor o en el código del backend.

------

### Pregunta 4: Las Promesas (La solución elegante)

* **4.1.** ¿Qué es una **Promesa (`Promise`)** en JavaScript? Describe detalladamente sus tres estados posibles: `pending`, `fulfilled` y `rejected`.
* **4.2.** ¿Cómo resuelven las promesas el problema del "Callback Hell"? Explica el papel que juegan los métodos `.then()`, `.catch()` y `.finally()` en el manejo de una promesa.

**[ESPACIO PARA TU RESPUESTA 4]**
* **4.1.**
Es un objeto que representa la eventual finalización (o el fallo) de una operación asíncrona y el valor que produce esa operación.
Una promesa es como un "acuerdo" o "promesa" de que algo pasará en el futuro:
* Ahora no tengo el resultado, pero te prometo que lo tendrás más adelante (éxito o error).

**`pending`**
Este es el estado inicial de toda promesa.
Significa que la operación aún no ha terminado, es decir, está en proceso.
En este punto, no se conoce todavía el resultado: podría completarse correctamente o fallar.

**`fulfilled`**
Este estado indica que la operación asíncrona se completó correctamente y que la promesa ahora devuelve un valor exitoso a través del método .then().

**`rejected`**
Este estado indica que la operación falló por alguna razón (un error, una conexión fallida, datos inválidos, etc.).
Cuando esto ocurre, la promesa devuelve un error manejado con .catch().

* **4.2.**
Las promesas resuelven el problema del "Callback Hell" mediante el encadenamiento de promesas, que sustituye los callbacks anidados por un flujo más lineal y legible utilizando los métodos .then() y .catch(). Esto evita la indentación excesiva, facilita la gestión de errores al agruparlos en un solo bloque .catch() y crea un código más mantenible.

**`.then()`** Cuando la promesa se cumple exitosamente.
El método .then() se ejecuta solo si la promesa fue resuelta correctamente (es decir, si su estado pasa de pending → fulfilled).

**`.catch()`** Cuando la promesa falla o se rechaza.
El método .catch() captura errores o rechazos (cuando la promesa pasa de pending → rejected).

**`.finally()`** Cuando la promesa termina (éxito o error).
El método .finally() se ejecuta siempre, sin importar si la promesa se resolvió o fue rechazada.
Se usa típicamente para limpiar recursos, detener loaders, o cerrar conexiones.

------

### Pregunta 5: Async/Await (Azúcar sintáctico)

* **5.1.** ¿Qué son las palabras clave **`async`** y **`await`**? ¿Qué problema vienen a solucionar o mejorar en comparación con el uso de `.then()` y `.catch()`?
* **5.2.** A menudo se dice que `async/await` es "azúcar sintáctico" sobre las Promesas. ¿Qué significa esta afirmación? Explícalo con tus palabras.
* **5.3.** Tomando como base el código que creaste para la pregunta 4.3, reescríbelo utilizando la sintaxis `async/await` y un bloque `try...catch` para manejar tanto el caso de éxito como el de error.

**[ESPACIO PARA TU RESPUESTA 5]**
* **5.1.**
async y await son palabras clave en programación asíncrona que permiten escribir código de manera más legible y similar a la programación síncrona, usando bloques try...catch para el manejo de errores en lugar de .then() y .catch(). async se usa para declarar una función que devolverá una Promesa, mientras que await pausa la ejecución de esa función hasta que la Promesa se resuelve, simplificando el encadenamiento de operaciones asíncronas y mejorando la gestión de errores.
**async y await** no son un reemplazo directo de .then() y .catch() sino un "azúcar sintáctico" que soluciona los problemas de legibilidad y manejo de errores que surgen al encadenar múltiples operaciones asíncronas con .then().
**Mejoran la legibilidad:** Reducen la anidación y simplifican la sintaxis, haciendo que el código asíncrono se parezca más al síncrono.
**Facilitan el manejo de errores:** Permiten usar bloques try...catch para centralizar el manejo de errores, lo que es más intuitivo para muchos desarrolladores que la cadena de .catch().

* **5.2.**
La afirmación "Azúcar Sintáctico" hace referencia a que es una forma más práctica o cómoda de realizar un código que ya existe. Es como la evolución del manejo de un código o un proceso que lo vuelve más entendible y más "facil" de manejar. En lo personal lo podría definir como evolución de un manejo buscando practicidad.



