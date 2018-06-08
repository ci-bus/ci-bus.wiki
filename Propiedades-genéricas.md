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
* `Acción` Añade un icono de bootstrap
* `Ejemplo` glyphicon: 'plus'
* `Iconos disponibles` [https://glyphicons.bootstrapcheatsheets.com/](https://glyphicons.bootstrapcheatsheets.com/)

### atributos html
* `attr` `id` `disable` `disabled` `name` `type` `href` `value` `src` `placeholder` `reload` `target`
* `Similitud` [http://api.jquery.com/attr/](http://api.jquery.com/attr/)

### propiedades css
* `css` `margin` `padding` `color` `border` `float` `shadow` `size` `weight` `align` `height` `width` `display` `cursor` `background`
* `Similitud` [https://api.jquery.com/css/](https://api.jquery.com/css/)

### hidden
* `Parámetros` 1. true o false
* `Acción` Oculta o muestra el elemento
* `Similitud` [http://api.jquery.com/hide/](http://api.jquery.com/hide/) [http://api.jquery.com/show/](http://api.jquery.com/show/)

### badge
* `Parámetros` 1. Texto para el badge
* `Acción` Añade un badge al elemento con el texto definido

### pull
* `Parámetros` 1. Texto left o right
* `Acción` Añade una clase al elemento pull-left o pull-right

### eventos
* `Parámetros` 1. Función
* `click` `dblclick` `mouseover` `mouseout` `focus` `blur`
* `Similitud` [https://api.jquery.com/click/](https://api.jquery.com/click/) [https://api.jquery.com/dblclick/](https://api.jquery.com/dblclick/) [https://api.jquery.com/mouseover/](https://api.jquery.com/mouseover/) [https://api.jquery.com/mouseout/](https://api.jquery.com/mouseout/) [https://api.jquery.com/focus/](https://api.jquery.com/focus/) [https://api.jquery.com/blur/](https://api.jquery.com/blur/)

### listener
* `Parámetros` 1. Objeto con definiciones de eventos
* `Similitud` [http://api.jquery.com/on/](http://api.jquery.com/on/)