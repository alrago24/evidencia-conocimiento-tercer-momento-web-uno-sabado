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








