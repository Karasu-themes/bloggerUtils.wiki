## bloggerUtils.stripTags()

> Remueve todas las etiquetas HTML de un string pasado como parametro

### ejemplo

```javascript
import { stripTags } from './node_modules/bloggerUtils/src/index.js';

const html = "<h1>Hola mundo</h1>";
console.log(stripTags(html));
//- Hola mundo
```