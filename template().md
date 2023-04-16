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

> en proceso...