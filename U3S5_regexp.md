# Sesión 7

# Unidad 3. Expresiones regulares

## Ejercicio 1 - Filtrado de datos con expresiones regulares

Se desea realizar una función que reciba una cadena con un listado de etiquetas y devuelva un array con las etiquetas que haya presentes.

Las etiquetas estarán formadas únicamente por caracteres alfanuméricos (letras y números). Para dar facilidades a los usuarios, podrán estar separadas de diferentes maneras: `,, ., :, ;, espacio en blanco`, etc.

Ejemplos de uso:

```javascript

    obtenerEtiquetas("eti1, eti2, eti3"); // ["eti1", "eti2", "eti3"]
    obtenerEtiquetas("eti1 eti2 eti3"); // ["eti1", "eti2", "eti3"]
    obtenerEtiquetas("eti1:eti2:eti3"); // ["eti1", "eti2", "eti3"]
    obtenerEtiquetas("eti1, eti2   ;  eti3"); // ["eti1", "eti2", "eti3"]
    obtenerEtiquetas("eti1.eti2  ,eti3"); // ["eti1", "eti2", "eti3"]

```

<details>

  <summary>Solución:</summary>

La forma más sencilla de conseguirlo es mediante expresiones regulares. Para ello, debemos filtrar los caracteres alfanuméricos y descartar el resto. Esto puede conseguirse mediante `/[a-z0-9]+/g`. El carácter `+` significa «uno o más caracteres» (lo utilizamos para no obtener cadenas vacías).

La función se encargaría de utilizar el método `match` para obtener los resultados. Un ejemplo de código sería:

```javascript

    function obtenerEtiquetas(cadena) {

        return cadena.match(/[a-z0-9]+/g);
    }

```

</details>


## Ejercicio 2 - Validación de un documento de identidad

¿Qué expresión regular utilizarías para comprobar un documento de identidad ficticio de **10 caracteres** con las siguientes reglas?

- Carácter *1*: un número entre *0* y *9* o una letra **A**, **B** o **C**.

- Caracteres *2* a *8*: números entre *0* y *9*.

- Carácter *9*: una letra **X**, **Y** o **Z**.

- Carácter *10*: un número entre *1* y *5*.

Crea en *JavaScript* varios ejemplos de documentos de identidad válidos y no válidos de ejemplo y escribe el código para testear el correcto funcionamiento de la expresión.

Claves de resolución:

- Divide el problema en cuatro partes: el primer carácter, los siete siguientes, el carácter 9 y el último.
- Recuerda que los corchetes `[]` permiten definir caracteres y rangos de los que elegir (`[LM]` hace referencia al carácter `L` o al carácter `M`).
- Idealmente, debes permitir mayúsculas y minúsculas.

<details>

  <summary>Solución:</summary>

Una solución puede ser: `/^[ABC0-9][0-9]{7}[XYZ][1-5]$/i`

- `^` → «Comienza por» (comienza por un carácter del conjunto siguiente).
- `[ABC0-9]` → Una letra **A**, **B** o **C**, o un número del *0* al *9*
- `[0-9]{7}` → Siete veces un número del *0* al *9* (siete números)
- `[XYZ]` → Una letra **X**, **Y** o **Z**.
- `[1-5]` → Un número del *1* al *5*.
- `$` → «Termina en» (la cadena termina en un número del conjunto anterior).

A continuación, se muestran algunos ejemplos de test:

```javascript

let regexpDoc = /^[ABC0-9][0-9]{7}[XYZ][1-5]$/i;

let doc1 = “a1234567x4”;
let doc2 = “a1234567x6”;
let doc3 = “31234567z4”;
let doc4 = “d312411231”;
let doc5 = “b312b112z1”;
let doc6 = “a3124112za”;

regexpDoc.test(doc1); // true
regexpDoc.test(doc2); // false
regexpDoc.test(doc3); // true
regexpDoc.test(doc4); // false
regexpDoc.test(doc5); // false
regexpDoc.test(doc6); // false


```

</details>

