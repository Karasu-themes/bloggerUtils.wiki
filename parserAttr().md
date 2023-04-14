## bloggerUtils.parserAttr()

> Crea un objeto de clave-valor en base a los atributos data que puedan o no existir en un texto dado.

## Ejemplo

```javascript
//- importamos la función
import { parserAttr } from './node_modules/bloggerUtils/src/index.js';

//- Obtenemos el texto que contiene atributos data
const html = `<div data-mi-clave="mi_valor" data-custom-title="Mi titulo personalizado"></div>`;

//- Obtenemos el objeto
const attr = parserAttr(html); 
//-> salida: {miClave: "mi_valor", customTitle: "Mi titulo personalizado"}
```