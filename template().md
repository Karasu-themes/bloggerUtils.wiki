## bloggerUtils.template()

> Template engine básico para manejar el diseño de tus complementos.

## ¿Qué es?

la función `template` es un pequeño **template engine** con directivas propias que te permitirá manejar de forma más comoda todo lo
que tenga que ver con el html de tu diseño abstraido de un objeto pasado como parametro.

## Modo de uso

```javascript
// importamos la función
import { template } from './node_modules/bloggerUtils/src/index.js';

// Creamos el objeto que almacenará los datos que usaremos en el template
const objTemplate = {
  title: "El mejor título del mundo",
  overview: "Éste es un ejemplo de un resumen de una entrada."
}

// Creamos el template para el ejemplo
const strTemplate = "<h2>{title}</h2> <p>{overview}</p>";

// Procesamos el template
console.log(template(strTemplate, objTemplate);
//- <h2>El mejor título del mundo</h2> <p>Éste es un ejemplo de un resumen de una entrada.</p>
```

## Directivas

Las directivas son trozos de código que te permiten manipular cierta lógica de tu diseño para darle más dinamismo.

### directiva de variables

La directiva de variables es la más básica de todas y permite obtener el valor de una propiedad de un objeto usando los brackets `{keyName}`.

### directiva if, else

La directiva if y else son dos directivas que te permitirán mostrar una parte de tu template si existe o no la propiedad establecida. Su sintaxis es la siguiente:

```
// directiva if
{if.keyName
// tu código aquí
/}

// directiva else
{else.keyName
// tu código aquí
/}
```

donde `keyName` es la propiedad que estamos revisando que existe o no.

### directiva loop

La directiva loop te permitirá recorrer un array de elementos y mostrarlos en tu template. Su sintaxis es ésta:

```
{loop.keyName
@index
@value
/loop}
```

donde `keyName` es el nombre de la propiedad que almacena el array. `@index` es el índice del loop y `@value` es el valor para cada elemento del array.

> Importante: la directiva loop no es compatible con objetos.

### directiva image

> en proceso...