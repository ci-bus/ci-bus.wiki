### require
* `Parámetros` 1. Objeto con las propiedades xtype, module, name y data (opcional)
* `Acción` Similar a la función cb.load
* `Ejemplo` require: {xtype: 'store', module: 'test', name: 'test', data: {action: 'dotest'}}

### cls
* `Parámetros` 1. Texto class
* `Acción` Aplica una clase al atributo class del elemento
* `Ejemplo` cls: 'form-control'
* `Similitud` [https://api.jquery.com/addClass/](https://api.jquery.com/addClass/)

### html
* `Parámetros` 1. Plain html, Objeto, elemnto
* `Acción` Aplica un html como contenido del elemento
* `Ejemplo` html: '\<p\>Test\</p\>'
* `Similitud` [http://api.jquery.com/html/](http://api.jquery.com/html/)

### text
* `Parámetros` 1. Plain html, Objeto, elemnto
* `Acción` Añade un texto plano o html al contenido del elemento
* `Ejemplo` html: 'Plain text'
* `Similitud` [http://api.jquery.com/append/](http://api.jquery.com/append/)

### glyphicon
* `Parámetros` 1. Texto icono
* `Acción` Añade un icono de boostrap
* `Ejemplo` glyphicon: 'plus'
* `Iconos disponibles` [https://glyphicons.bootstrapcheatsheets.com/](https://glyphicons.bootstrapcheatsheets.com/)