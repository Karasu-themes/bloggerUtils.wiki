## bloggerUtils.storage()

> Devuleve un set de funciones CRUD para manipular la api de localStorage

### storage.create( name, value )

> Crea un valor en localStorage

```javascript
import { storage } from './node_modules/bloggerUtils/src/index.js';
const ls = storage();
ls.create("mi-nombre", "mi-valor")
```

### storage.read( name )

> Lee un valor que esté almacenado en localStorage

```javascript
import { storage } from './node_modules/bloggerUtils/src/index.js';
const ls = storage();
const miValor = ls.read("mi-nombre");
console.log(miValor);
//- mi-valor
```

### storage.remove( name )

> Quita de localStorage un valor especificado

```javascript
import { storage } from './node_modules/bloggerUtils/src/index.js';
const ls = storage();
ls.remove("mi-nombre")
```

### storage.update( name, value )

> Actualiza el valor especificado

```javascript
import { storage } from './node_modules/bloggerUtils/src/index.js';
const ls = storage();
ls.update("mi-nombre", "mi-valor-actualizado")
```

### storage.clear()

> vacía todo los valores almacenados en localStorage

```javascript
import { storage } from './node_modules/bloggerUtils/src/index.js';
const ls = storage();
ls.clear();
```