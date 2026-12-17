# Sesión 8

# Unidad 4. Programación asíncrona. Callbacks, promesas, async/await

## Ejercicio 1 - Errores en el trabajo con callbacks

El código que se proporciona a continuación no funciona bien. ¿Por qué? ¿Cómo podrías arreglarlo?

```javascript

let temporizador = {
  cuentaAtras: () => {
    setTimeout(function() {
      console.log(`Ha terminado el temporizador de ${this.tiempo} ms.`);
    }, this.tiempo);
  }
};
temporizador.tiempo = 2000;
temporizador.cuentaAtras();

```

*Claves de resolución*

- Ejecuta el código en la consola del navegador o en *NodeJS*:
  - ¿Se produce el tiempo de espera?
  - ¿Se muestra el texto correcto?
- Observa cómo están definidas las funciones `cuentaAtras` y el *callback* de `setTimeout`.
- Recuerda cómo funciona `this` en las funciones *JavaScript*.

<details>

  <summary>Solución:</summary>

El programa muestra un **texto incorrecto** (hace referencia a `undefined`) y no realiza el tiempo de espera.

Hay dos fallos en el programa:

1. El método `cuentaAtras` está definido como función *flecha*. Eso quiere decir que no define `this`. Por tanto, no puede acceder a la propiedad tiempo del objeto, utilizada como segundo parámetro de `setTimeout` para indicar el tiempo de espera, por lo que el temporizador se lanza con tiempo *0* (ejecución inmediata). La solución es utilizar una función convencional.

2. El *callback* de `setTimeout` está definido como función convencional. Eso quiere decir que define su propio `this`. Pero, puesto que la función de *callback* es una función anónima y se lanza sin contexto de objeto, `this` apunta al *objeto global*. Por tanto, `this.tiempo` no está definido en el texto del mensaje. La solución es utilizar una función *flecha*: de esta manera, el *callback* no definirá su propio `this`, por lo que lo buscará en el contexto léxico de `cuentaAtras`, donde sí que está definido (siempre que hayamos solucionado el fallo anterior), ya que se ha ejecutado como `temporizador.cuentaAtras()` (referencia implícita al objeto `temporizador`).

A continuación se muestra el código correcto:


```javascript
let temporizador = {
  cuentaAtras: function() {
    setTimeout(() => {
       console.log(`Ha terminado el temporizador de ${this.tiempo} ms.`);
    }, this.tiempo);
  }
};
temporizador.tiempo = 2000;
temporizador.cuentaAtras();

```

</details>


## Ejercicio 2 - Un cronómetro sencillo

La función `setInterval` funciona de manera parecida a `setTimeout`, pero con la diferencia de que ejecuta la función callback de manera periódica cada intervalo de tiempo. Así, el código `let temp1 = setInterval(miFuncion, 1000)` ejecutará `miFuncion()` cada segundo. Para detener su ejecución hay que utilizar `clearInterval` indicando como parámetro la variable que apunta al temporizador: en el caso del ejemplo, sería `clearInterval(temp1)`.

Utilizando `setInterval`, crea un cronómetro que muestre el número de segundos transcurridos en una página web. Debe incorporar un botón de *inicio/parada* y un botón de *puesta a cero*.

<details>

  <summary>Solución:</summary>


```html
<!DOCTYPE html>
<html lang="es">
    <head>
	<meta charset="utf-8">
	<meta name="viewport" content="width=device-width, initial-scale=1">
	<title>Cronómetro</title>
    </head>
    <body>
	<div id="app">
	    <div id="tiempo">0</div>
	    <button id="inicio">Iniciar</button>
	    <button id="reset">Poner a 0</button>
	</div>

	<script>
	 // Variable global que almacena el número de segundos
	 let segundos = 0;

	 // Variable que indica si el temporizador está en marcha
	 let contando = false;

	 // Variable que almacenará el temporizador
	 let timer;

	 // Botones
	 let inicio = document.getElementById("inicio");
	 let reset = document.getElementById("reset");

	 // Capa para mostrar el tiempo transcurrido
	 let tiempo = document.getElementById("tiempo");

	 // Puesta a 0
	 reset.addEventListener("click", function() {
	     // Detenemos el temporizador
	     clearInterval(timer);
	     // Reseteamos la variable que lleva la cuenta de los segundos
	     segundos = 0;
	     // Ponemos el texto a 0
	     tiempo.innerHTML = "0";
	     // Activamos 'contando'
	     contando = false;
	     // Actualizamos el botón inicio/parada
	     inicio.innerHTML = "Iniciar";
	 });

	 // Inicio / parada
	 inicio.addEventListener("click", function() {
	     if (contando) {
		 // Si está en marcha, paramos el timer
		 clearInterval(timer);
		 // Desactivamos 'contando'
		 contando = false;
		 // Actualizamos el botón inicio/parada
		 inicio.innerHTML = "Iniciar";
	     } else {
		 // Si está parado, arrancamos el timer
		 timer = setInterval(function() {
		     // Cuando transcurra el período, actualizamos la variable
		     // y la mostramos en la capa correspondiente
		     tiempo.innerHTML = segundos++;
		 }, 1000);
		 // Activamos 'contando'
		 contando = true;
		 // Actualizamos el botón inicio/parada
		 inicio.innerHTML = "Detener";
	     }
	 });
	</script>
    </body>
</html>

```

</details>



## Ejercicio 3 - Errores en el trabajo con promesas

El código que se proporciona a continuación no funciona bien. ¿Por qué? ¿Cómo podrías arreglarlo?

```javascript

function temporizador(tiempo) {
  return new Promise(function(resolver, rechazar) {
    setTimeout(function() {
      resolver(`Temporizador de ${tiempo} ms terminado`);
    }, tiempo);
  });
}

let resultado = temporizador(3000);
console.log(`El valor que devuelve el temporizador es: ${resultado}.`);

```

Claves de resolución:
- Ejecuta el programa en *NodeJS* o en la consola del navegador. Observa qué aparece por pantalla.
- Analiza el código y observa qué valor devuelve la función `temporizador`.

<details>

  <summary>Solución:</summary>

El problema es que la función `temporizador` devuelve una promesa. Por tanto, el texto que se muestra es El valor que devuelve el `temporizador` es: `[object Promise]`.
Para solucionar el problema, hay que procesar correctamente el resultado de la promesa mediante `then`. A continuación se muestra un ejemplo:

```javascript

function temporizador(tiempo) {
  return new Promise(function(resolver, rechazar) {
    setTimeout(function() {
      resolver(`Temporizador de ${tiempo} ms terminado`);
    }, tiempo);
  });
}

temporizador(3000).then(resultado => console.log(`El valor que devuelve el temporizador es: ${resultado}.`));

```

</details>

## Ejercicio 4 - Encadenamiento de promesas

Crea un programa que utilice promesas para ejecutar tres temporizadores en serie: cuando finalice el primer temporizador debe comenzar el segundo, y cuando finalice el segundo debe comenzar el tercero.

Se debe mostrar un mensaje por la consola cuando finalice cada temporizador. Además, se debe mostrar un mensaje al finalizar, independientemente de si se produce un error en algún temporizador.

<details>

  <summary>Solución:</summary>

En primer lugar, se debe crear una función basada en `setTimeout` que devuelva una promesa que se resuelva cuando finalice el temporizador. Puedes utilizar la que se propone en el apartado teórico.

Para ejecutar promesas en serie, se debe devolver una nueva promesa cuando se resuelva la promesa anterior. Esta acción se realiza encadenando métodos `then` que devuelvan una nueva promesa.

Para mostrar los mensajes, independientemente de si la promesa se resuelve o se rechaza, puedes utilizar `finally`.

```javascript
// Función que trabaja con temporizadores en forma de promesas
function temporizador(tiempo) {
    // Devuelve una promesa
    return new Promise(function(resolver, rechazar) {
	// Se ejecuta un temporizador
	setTimeout(function() {
	    // Cuando se agota el tiempo se resuelve la promesa
	    // El resultado de la ejecución es una cadena de texto
	    resolver(`Temporizador de ${tiempo} ms terminado`);
	}, tiempo);
    });
}

// Se lanza el primer temporizador
temporizador(2000).then(resultado => {
    // Resultado del primer temporizador
    console.log(resultado);
    // Cuando termina, se lanza el segundo temporizador. Se devuelve su promesa.
    return temporizador(2000);
}).then(resultado => {
    // Resultado del segundo temporizador
    console.log(resultado);
    // Cuando termina el segundo temporizador, se lanza el tercero. Se devuelve su promesa.
    return temporizador(2000);
}).then(resultado => {
    // Resultado del tercer temporizador
    console.log(resultado);
}).catch((error) => {
    // Captura de errores 
    console.log("Se ha producido un error");
}).finally(() => {
    // Se muestra un texto en pantalla independientemente de si hay algún error o no
    console.log("Fin del ciclo de temporizadores")
});

```

</details>



## Ejercicio 5 - Conversión de promesas a async/await

Transforma el código del ejemplo estudiado en la sección Un ejemplo: **API Media Devices** del *Apartado 2* para que utilice `async/await` en lugar de promesas.

*Claves de resolución*

- Recuerda que solo puedes utilizar `await` dentro de módulos y de funciones definidas como `async`.
- `await` espera a que se resuelva la promesa y devuelve directamente el resultado.

<details>

  <summary>Solución:</summary>

La mayor dificultad que tiene este ejercicio es recordar que `await` no se puede utilizar directamente en el programa principal si no se utilizan módulos. Hay por ello dos soluciones:

1. Modificar la etiqueta `<script>` del archivo HTML para que incluya el atributo `type=”module”`. De esta manera, se podrá utilizar `await` directamente en el programa principal.

2. Definir una función `async` que albergue el código del programa. Después de definirla, el programa principal deberá realizar la llamada a dicha función. A continuación, se proporciona el código correspondiente a la segunda propuesta:

```javascript

// Definición de función ‘async’
async function programaPrincipal() {

  var videoDisplay = document.getElementById(“videoDisplay”);
  var errorDisplay = document.getElementById(“errorDisplay”);
  
  // Opciones de captura
  var opciones = {
    audio: false,
    video: true
  };

  // Control de errores con ‘try...catch’
  try {
    // Llamada a la función asíncrona con ‘await’
    let stream = await navigator.mediaDevices.getUserMedia(opciones);
    videoDisplay.srcObject = stream;
  } catch(error) {
    errorDisplay.innerHTML = `Error ${error.message}`;
  }
}

// Ejecución del programa
programaPrincipal();

```
</details>



## Ejercicio 6 - Procesamiento de múltiples promesas en paralelo con async/await

Crea un programa basado en promesas que lance tres temporizadores con distintos tiempos en paralelo. A continuación, el programa debe esperar utilizando `await` a que finalicen los tres. Una vez que hayan finalizado, el programa deberá mostrar en la consola los valores que devuelvan.

<details>

  <summary>Solución:</summary>

Puedes lanzar los temporizadores uno a uno y a continuación utilizar tres `await` para esperar a que las promesas que devuelven se resuelvan. La única precaución que debes tener es, en primer lugar, lanzar la promesa, y en segundo lugar, ejecutar `await`: si no lo haces así, los temporizadores se ejecutarán en serie (uno después de otro).

Sin embargo, la solución anterior mostrará el primer resultado en cuanto esté listo: si el primer temporizador es el de menor tiempo, se mostrará su resultado sin esperar a que los otros dos finalicen. Así, la solución pasa por utilizar `Promise.all`, que devuelve una única promesa que se resuelve cuando finalice el conjunto y además puede ser procesada por un único `await`: el resultado será un *array* con los resultados de cada temporizador. El código sería el siguiente:

```javascript

function temporizador(tiempo) {
    // Devuelve una promesa
    return new Promise(function(resolver, rechazar) {
	// Se ejecuta un temporizador
	setTimeout(function() {
	    // Cuando se agota el tiempo se resuelve la promesa
	    // El resultado de la ejecución es una cadena de texto
	    resolver(`Temporizador de ${tiempo} ms terminado`);
	}, tiempo);
    });
}

// Función asíncrona para poder ejecutar 'await'
async function programaPrincipal() {
    // Se lanzan las 3 promesas a la vez. Se espera a que acaben las 3.
    let resultados = await Promise.all([temporizador(2000), temporizador(4000), temporizador(3000)]);

    for (let resultado of resultados) {
	console.log(resultado);
    }
}

// Ejecución del programa
programaPrincipal();

// Otra opción sería lanzar las promesas en primer lugar:

// let p1 = temporizador(2000);
// let p2 = temporizador(4000);
// let p3 = temporizador(3000);

// Y esperar a que se resuelvan en segundo lugar. Sin embargo, a los 2 segundos
// se mostrará el primer resultado, sin esperar a que los otros temporizadores terminen.

// console.log(await p1);
// console.log(await p2);
// console.log(await p3);



// Por último, el código siguiente no funcionaría, ya que en este caso los temporizadores
// se ejecutarían en serie (uno a continuación del otro)

// console.log(await temporizador(2000));
// console.log(await temporizador(4000));
// console.log(await temporizador(3000));


```

</details>
