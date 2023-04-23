## bloggerUtils.parserConfig()

> parserConfig genera un objeto de clave-valor en base a una sintaxis sencilla de entender y usar

## Sintaxis

```
$key{value}
```

La sintaxis empleada en `parserConfig` se basa en el siguiente texto: `$key{value}` dónde `key` es cualquier combinación de caracteres que representan una propiedad de un objeto y `{value}` siendo `value` el valor asociado a dicha propiedad. La función parserConfig está pensada para generar código de configuración que necesitemos que el usuario final manipule en nuestro complemento, su sintaxis sencilla y fácil de manejar será de ayuda para aquellas personas que no tengan conocimiento del lenguaje (javascript).

## Modo de uso

Idealmente recomiendo utilizar ésta función desde un atributo data (para obtener los valores), pero es válido usarla cómo mejor le acomode al desarrollador. Para efectos prácticos se usará la forma recomendada (usando atributos data).

### ejemplo

```html
<div data-config='$limitPost{12} $showImage{true} $setOrder{desc}' class='parser-config'>
<!-- código -->
</div>
```

```javascript
//- importamos la función
import { parserConfig } from './node_modules/bloggerUtils/src/index.js';

//- Obtenemos el set de configuración almecenado en un atributo data
const node = document.querySelector('.parser-config');
const config = parserConfig(node.getAttribute('data-config'));
//- Salida
/*
{
  limitPost: 12,
  showImage: true,
  setOrder: "desc",
}
*/
```
