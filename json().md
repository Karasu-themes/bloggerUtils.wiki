## bloggerUtils.json()

> Decodifica y codifica a formato json y viceversa

### json().decode()

Convierte un objeto json a un objeto de javascript

```javascript
//- importamos la función
import { json } from './node_modules/bloggerUtils/src/index.js';
const decode = json().decode(`{"title": "mi titulo"}`)
//- {title: "mi titulo"}
```

### json().encode()

Convierte un objeto de javascript a un objeto json

```javascript
//- importamos la función
import { json } from './node_modules/bloggerUtils/src/index.js';
const decode = json().encode({title: "mi titulo");
//- {"title": "mi titulo"}
```