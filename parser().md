## bloggerUtils.Parser()

> Convierte un objeto de los feed de blogger (entry) a un objeto más cómodo de utilizar

### ejemplo

```javascript
//- importamos la función
import { parser } from './node_modules/bloggerUtils/src/index.js';


const entries = json.feed.entry; //- Obtenemos los feed de blogger
entries.forEach(entry => {
  const data = parser(feed, {});
  //- resto del código...
})
```

## Propiedades
Una vez parseado el objeto, éste devuelve un nuevo objeto con las siguientes propiedades.

| propiedad  | valor  | Tipo de valor |
| ------------ | ------------ | ------------ |
| `title`  | título de la entrada | `string` |
|  `url` | URL de la entrada  | `string` |
|  `postID` | ID de la entrada| `string/Number` |
|  `blogID` | ID del blog  | `string/Number` |
|  `image` | URL de la primera imagen de la entrada | `string` |
|  `thumbnail` | URL de la miniatura de la entrada  | `string` |
|  `body` | Contenido de la entrada  | `string` |
|  `summary` | Resumen de la entrada  | `string` |
|  `labels` | Lista de las etiquetas de la entrada  | `array` |
|  `authorName` | Nombre del autor de la entrada | `string` |
|  `authorUri` | URL al perfil del autor  | `string` |
|  `datePost` | Fecha de publicación de la entrada  | `string` |
|  `postUpdate` | Fecha de la ultima actualización de la entrada  | `string` |
|  `datePostIso8601` | Fecha de publicación de la entrada en formato Iso8601  | `string` |

### Atributos data

Adicionalmente se incluyen todos los atributos data que puedan existir en el contenido de la entrada actual usando la función `parserAttr()`