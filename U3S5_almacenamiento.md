# Sesión 7

# Unidad 3. Almacenamiento en el navegador

## Ejercicio 1 - Almacenamiento de objetos en *LocalStorage*

Escribe un programa que efectúe lo siguiente:

- Crear tres objetos coche a partir del constructor.
- Almacenar dichos objetos en un *array*.
- Guardar el *array* de objetos en el almacenamiento local, en la clave **coches**.
- Recuperar la lista de objetos del almacenamiento local.
- Crear una nueva lista de objetos completamente funcionales (que puedan ejecutar el método **arrancar**) a partir de la lista recuperada.


Función constructora:

```javascript

function Coche(marca, color) {
    this.marca = marca;
    this.color = color;

    this.arrancar = function() {
	console.log(`Arrancando un coche ${this.marca} de color ${this.color}`);
    }
}

```

<details>

  <summary>Solución:</summary>

```html

<!DOCTYPE html>
<html>
    <head>
	<meta charset="UTF-8">
	<title>Almacenamiento de objetos en LocalStorage</title>
    </head>
    <body>

	<script>

	function Coche(marca, color) {
    	this.marca = marca;
    	this.color = color;

    	this.arrancar = function() {
			console.log(`Arrancando un coche ${this.marca} de color ${this.color}`);
    	}
	}

	let coche1 = new Coche("Seat","Rojo");
	let coche2 = new Coche("Audi","Blanco");	
	let coche3 = new Coche("Volkswagen","Gris");

	let coches = [];

	coches.push(coche1);
	coches.push(coche2);
	coches.push(coche3);

	localStorage.setItem("coches",JSON.stringify(coches));

	let cochesRecuperados = JSON.parse(localStorage.getItem("coches"));

	for (let coche of cochesRecuperados) {

		let cocheRehidratado = new Coche(coche.marca,coche.color);
	
		cocheRehidratado.arrancar();
	
	}
	
	</script>
    </body>

</html>

```

</details>


## Ejercicio 2 - Almacenamiento y carga de preferencias de usuario

Crea una página web que cargue la preferencia de idioma configurada por el usuario. Dicha preferencia estará almacenada en la clave idioma del almacenamiento local. La página debe mostrar también un formulario con un campo de texto para cambiar ese ajuste: al enviar el formulario, se almacenará la nueva preferencia en la clave de almacenamiento.

La página deberá leer la preferencia al completarse la carga en el navegador. La preferencia almacenada deberá mostrarse en el campo de formulario. En el caso de que no haya ninguna preferencia definida, el idioma por defecto será castellano.

*Claves de resolución*:

- Identifica los eventos que tienes que manejar: la carga de la página y el envío del formulario.
- Recuerda que el formulario no debe enviarse.


<details>

  <summary>Solución:</summary>

```html

<!DOCTYPE html>
<html>
  
   <head>
    <meta charset=”UTF-8”>
    <title>Almacenamiento y carga de preferencias de usuario</title>
   </head>

  <body>
    
    <form name=”preferenciaIdioma”>
      <input id=”idioma” name=”idioma” type=”text”>
      <button type=”submit”>Guardar</button>
    </form>

    <script>
     
	let campoIdioma = document.forms.preferenciaIdioma.elements.idioma;
    
	// Carga de la página
	document.addEventListener(“DOMContentLoaded”, function(evento) {
		// Leer preferencia de almacenamiento local y usar valor por defecto
		// en caso de que no esté definida
		let idioma = localStorage.getItem(“idioma”) || “castellano”;
	});
       
	// Actualizar campo de formulario con el valor guardado
	campoIdioma.value = idioma;
     
	// Evento de envío del formulario
	document.forms.preferenciaIdioma.addEventListener(“submit”, function(evento) {
		// Impedir envío
		evento.preventDefault();
		// Guardar preferencia en almacenamiento local
		localStorage.setItem(“idioma”, campoIdioma.value);
	});
    </script>
  </body>
</html>

```

</details>


