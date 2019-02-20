# Javascript

## Indice

* [Acerca del lenguaje](#Acerca-Del-Lenguaje)
* [Palabras reservadas](#Palabras-Reservadas)

## Acerca del lenguaje

Javascript es un leguaje interpretado (que se va ejecutando linea por linea) diseñado originalmente para ser ejecutado en la web en la computadora de los usuarios, pero actualmente usado en todo tipo de escenarios.

## Palabras reservadas

Las palabras reservadas son palabras del lenguaje que tienen una función específica del mismo lenguaje. Estas palabras no deben de ser usadas por el usuario como identificadores. [Lista de palabras reservadas](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#Keywords).

## Variables

Las variables son palabras que almacenan información. Existen 3 palabras reservadas para la declaración de variable:

* **var**: las variables declaradas con esta palabra pueden ser accesadas en todos lados
* **let**: Las variables de tipo let solo pueden ser accesadas dentro del bloque de código donde se declaro (Un bloque esta limitado por {}, o el bloque general que seria el documento sin llaves).
* **const**: Igual que let con la diferencia que el valor no puede ser cambiado.

Para declarar una variable se hace de la siguiente forma:

> < keyword(var, let o const) > nombre_de_la_variable = dato;

Para más información: [Frugence Fidel blog](http://frugencefidel.com/blogs/javascript-variables---var-let-and-const
)

## Tipos de datos

En javascript existen multiples tipos de datos, las variables pueden almacenar cualquiera:

* numeros: 1,2,3,4, 5.0, 3.1415
* cadenas de caracteres: 'hola', "adios", \`Esto tambien es una cadena de caracteres\`
* booleanos: true, false
* nulo: null
* sin definir: 
* objetos: [Ver sección más adelante](#Objetos)

[Más informacion](https://www.todojs.com/tipos-datos-javascript-es6/)

## Booleanos

Los booleanos son de gran importancia en la computación, ya que son los que nos permiten generar condiciones. Los booleanos muchas veces se generan sin darnos cuenta, por ejemplo: 5>8? Falso; 5>3? Verdadero

Como vemos, en este caso se realizo la comparación de dos números

## Declaraciones condicionales

> Si estas leyendo esto: entonces entenderas declaraciones condicionales \
Si no: no lo entenderas.

El ejemplo anterior es un ejemplo de declaración condicional, es una selección de camino en base a una condición. En javascript se escribe de la siguiente forma:

> if(condicion){\
\<Todo lo que se hace si se cumple la condicion> \
} else {\
\<Todo lo que se hace si no se cumple>\
}

Es posible anidar multiples if para tener multiples caminos. También es posible evaluar más de una condición en un if (si se desean que dos condiciones se cumplan o alguna interacción entre ellas).

## Iteraciones

## Objetos

## Funciones



## Clases

## Callbacks