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

Crea una función constructora llamada `Videojuego` que permita generar objetos con las características de cada `videojuego`. La función tendrá **cinco parámetros**: `titulo`, `plataforma`, `genero`, `precio` y `disponible`. El **objeto** creado a partir de este constructor deberá tener las siguientes propiedades:

- `titulo`: nombre del videojuego
- `plataforma`: plataforma en la que se juega (*PC*, *PS5*, *Xbox*, *Switch*...)
- `genero`: género del videojuego
- `precio`: precio del videojuego
- `disponible`: indica si está disponible (booleano)
- `cambiarDisponibilidad`: función que permite modificar el estado de disponibilidad del videojuego. El método recibirá un booleano e indicará si el videojuego pasa a estar disponible o no.
- `mostrarInformacion`: que muestre por consola los datos del videojuego con un formato similar al siguiente:

```
--- INFORMACIÓN DEL VIDEOJUEGO ---
Título: The Legend of Zelda
Plataforma: Switch
Género: Aventura
Precio: 59.99 €
Disponible: Sí
----------------------------------
```

Utiliza este código inicial:

```javascript
// Función constructora
function Videojuego(titulo, plataforma, genero, precio, disponible) {

    // TODO: Inicializar las propiedades

    // TODO: Crear el método mostrarInformacion()

    // TODO: Crear el método cambiarDisponibilidad()
}


// Crear tres videojuegos
const juego1 = new Videojuego("The Legend of Zelda","Switch","Aventura",59.99,true);

const juego2 = new Videojuego("FIFA 25","PS5","Deportes",69.99,true);

const juego3 = new Videojuego("Minecraft","PC","Sandbox",29.99,false);

// Mostrar información de los videojuegos
juego1.mostrarInformacion();
juego2.mostrarInformacion();
juego3.mostrarInformacion();


// Cambiar la disponibilidad de Minecraft
juego3.cambiarDisponibilidad(true);

// Volver a mostrar su información
juego3.mostrarInformacion();
```

<details>

  <summary>Solución:</summary>

   ```javascript
  
  // Función constructora
function Videojuego(titulo, plataforma, genero, precio, disponible) {

    // Inicialización de propiedades
    this.titulo = titulo;
    this.plataforma = plataforma;
    this.genero = genero;
    this.precio = precio;
    this.disponible = disponible;

    // Método para mostrar la información
    this.mostrarInformacion = function() {

        console.log("--- INFORMACIÓN DEL VIDEOJUEGO ---");
        console.log("Título: " + this.titulo);
        console.log("Plataforma: " + this.plataforma);
        console.log("Género: " + this.genero);
        console.log("Precio: " + this.precio + " €");

        if (this.disponible) {
            console.log("Disponible: Sí");
        } else {
            console.log("Disponible: No");
        }

        console.log("-------------------------------");
    };

    // Método para cambiar la disponibilidad
    this.cambiarDisponibilidad = function(estado) {

        this.disponible = estado;

        console.log("Se ha actualizado la disponibilidad de " + this.titulo);
    };
}
  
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

**Gestión de una biblioteca con clases en JavaScript**

Desarrolla una pequeña aplicación para gestionar los libros de una biblioteca utilizando la sintaxis de clases (`class`) de *JavaScript*.

Define una clase llamada `Libro` con las siguientes propiedades (que se inicializarán mediante un constructor):

- `titulo`
- `autor`
- `anyo`
- `disponible` (booleano que indica si el libro está disponible)

Implementar los siguientes métodos:

- `mostrarInformacion()`: muestra por consola los datos del libro.
- `prestar()`: cambia el estado del libro a no disponible. Si ya está prestado, muestra un mensaje indicándolo.
- `devolver()`: cambia el estado del libro a disponible. Si ya está disponible, muestra un mensaje indicándolo.

Crea tres instancias de la clase `Libro` y realiza las siguientes operaciones:

1. Muestra la información de los tres libros.
2. Presta el `libro 1`.
3. Intenta prestar nuevamente el `libro 1`.
4. Devuelve el `libro 3`.
5. Muestra de nuevo la información de los tres libros.

Código inicial:

```javascript

class Libro {

    constructor(titulo, autor, anio, disponible) {
        // Inicializar las propiedades
    }

    mostrarInformacion() {
        // Mostrar los datos del libro
    }

    prestar() {
        // Comprobar disponibilidad y prestar el libro
    }

    devolver() {
        // Comprobar disponibilidad y devolver el libro
    }

}

// Crear las tres instancias
const libro1 = new Libro("El Quijote", "Miguel de Cervantes", 1605, true);
const libro2 = new Libro("Cien años de soledad", "Gabriel García Márquez", 1967, true);
const libro3 = new Libro("1984", "George Orwell", 1949, false);

// Realizar las operaciones solicitadas

```





<details>

  <summary>Solución:</summary>

   ```javascript

    
class Libro {

    // Constructor
    constructor(titulo, autor, anyo, disponible) {
        this.titulo = titulo;
        this.autor = autor;
        this.anyo = anyo;
        this.disponible = disponible;
    }

    // Método para mostrar la información
    mostrarInformacion() {

        console.log("------ INFORMACIÓN DEL LIBRO ------");
        console.log("Título: " + this.titulo);
        console.log("Autor: " + this.autor);
        console.log("Año: " + this.anyo);

        if (this.disponible) {
            console.log("Disponible: Sí");
        } else {
            console.log("Disponible: No");
        }

        console.log("-----------------------------------");
    }

    // Método para prestar un libro
    prestar() {

        if (this.disponible) {
            this.disponible = false;
            console.log("El libro " + this.titulo + " ha sido prestado.");
        } else {
            console.log("El libro " + this.titulo + " ya está prestado.");
        }

    }

    // Método para devolver un libro
    devolver() {

        if (!this.disponible) {
            this.disponible = true;
            console.log("El libro " + this.titulo + " ha sido devuelto.");
        } else {
            console.log("El libro " + this.titulo + " ya está disponible.");
        }

    }

}


// Crear las tres instancias
const libro1 = new Libro("El Quijote","Miguel de Cervantes",1605,true);
const libro2 = new Libro("Cien años de soledad","Gabriel García Márquez",1967,true);
const libro3 = new Libro("1984","George Orwell",1949,false);


// 1. Mostrar información de los tres libros
libro1.mostrarInformacion();
libro2.mostrarInformacion();
libro3.mostrarInformacion();


// 2. Prestar El Quijote
libro1.prestar();


// 3. Intentar prestar nuevamente El Quijote
libro1.prestar();


// 4. Devolver 1984
libro3.devolver();


// 5. Mostrar nuevamente la información
libro1.mostrarInformacion();
libro2.mostrarInformacion();
libro3.mostrarInformacion();
   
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
