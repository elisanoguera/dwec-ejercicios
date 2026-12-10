# Sesión 2 - Unidad 2. JavaScript

## Ejercicio 1 - Construcción objeto mediante un literal

Crea un objeto libro con las propiedades: titulo, autor y paginas. El objeto debe incluir un método que imprima en una frase los datos de libro. Invoca al método `mostrar` para ver los datos del libro.

<details>

  <summary>Solución:</summary>

  ```javascript

    let libro = {
      titulo: "El Principito",
      autor: "Antoine de Saint-Exupéry",
      paginas: 96,
      mostrar: function () {
          console.log(`El libro "${this.titulo}" fue escrito por ${this.autor} y tiene ${this.paginas} páginas.`);
      }
    };

    libro.mostrar();

  ```

</details>


## Ejercicio 2 - Funciones constructoras


<details>

  <summary>Solución:</summary>

   ```javascript
  
    // SOLUCIÓN
  
   ```

</details>


## Ejercicio 3 - Object.Create()

Crea el código necesario para crear la siguiente estructura de prototipos:

![Prototipos](./img/prototipos.png)

Se deben poder crear objetos basados en cualquiera de los tres prototipos indicados. Puedes utilizar cualquiera de los tres sistemas estudiados:

- Sintaxis `class`

- Funciones constructoras

- Objetos enlazados con `Object.create`

<details>

  <summary>Solución:</summary>

  A continuación, se muestra el código *JavaScript* utilizando `Object.create`. Puedes ejecutarlo directamente en la consola del navegador (abriendo una pestaña nueva, pulsando `F12`, seleccionando *Consola* y escribiendo el código) o incorporarlo dentro de una etiqueta `<script>` dentro de un documento *HTML*.

  ```javascript

    // Enemigo
    let Enemigo = {
      energia: 10,
      mover: function() {
	      console.log("Me muevo.");
        }
    }

    // Orco
    let Orco = Object.create(Enemigo); // Enlace vía prototipo
    Orco.fuerza = 15;
    Orco.disparar = function() {
      console.log("Disparo con mi poderoso arco.");
    }

    // Troll
    let Troll = Object.create(Enemigo); // Enlace vía prototipo
    Troll.fuerza = 20;
    Troll.golpear= function() {
      console.log("Golpeo con mi martillo de guerra.");
    }

    // Crear un enemigo
    let enemigo1 = Object.create(Enemigo);
    console.log(enemigo1.energia); // 10
    console.log(enemigo1.mover()); // Me muevo.

    // Crear un orco
    let orco1 = Object.create(Orco);
    console.log(orco1.energia); // 10
    console.log(orco1.fuerza); // 15
    console.log(orco1.mover()); // Me muevo.
    console.log(orco1.disparar()); // Disparo con mi poderoso arco.

    // Crear un troll
    let troll1 = Object.create(Troll);
    console.log(troll1.energia); // 10
    console.log(troll1.fuerza); // 20
    console.log(troll1.mover()); // Me muevo.
    console.log(troll1.golpear()); // Golpeo con mi martillo de guerra

  ```

</details>


## Ejercicio 4 - Class



<details>

  <summary>Solución:</summary>

   ```javascript

    // SOLUCIÓN
   
   ```

</details>


## Ejercicio 5 - This

Analiza el siguiente código e indica qué resultado se mostrará en las seis líneas indicadas.

```javascript

function Persona(nombre, apellido) {
  this.nombre = nombre;
  this.apellido = apellido;
  this.saludar = function () {
    return `${this.nombre} ${this.apellido}`;
  }
}

let persona1 = new Persona(“Ana”, “Pérez”);
let persona2 = new Persona(“Lucía”, “Martínez”);
let persona3 = new Persona(“Inés”, “González”);

let saludo1 = persona1.saludar.bind(persona3);
let saludo2 = persona2.saludar;

persona1.saludar() ; // 1
persona2.saludar() ; // 2
persona1.saludar.call(persona3); //3
persona1.saludar.apply(persona2); // 4
saludo1(); // 5
saludo2(); // 6

```

*Claves de resolución*

`saludar` hace referencia a `this`. Recuerda que `this` es una referencia dinámica que no depende del lugar de declaración de la función, sino de dónde y cómo se produzca la llamada a dicha función.

<details>

  <summary>Solución:</summary>

   ```javascript

    persona1.saludar() ; // Ana Pérez (enlace implícito)
    persona2.saludar() ; // Lucía Martínez (enlace implícito)
    persona1.saludar.call(persona3); // Inés González (enlace explícito a ‘persona3’)
    persona1.saludar.apply(persona2); // Lucía Martínez (enlace explícito a ‘persona2’)
    saludo1(); // Inés González (enlace explícito mediante ‘bind’)
    saludo2(); // undefined undefined (busca en el objeto global, donde no están definidas ni ‘nombre’ ni ‘apellido’

   ```

</details>
