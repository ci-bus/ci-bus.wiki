### cb.autoname()
* `Parámetros` 1. Prefijo (opcional) por defecto es 'autoname'
* `Return` Devuelve un string único formado por prefijo, '_' y un número

### cb.autoid()
* `Parámetros` 1. Prefijo (opcional) por defecto es 'autoid'
* `Return` Devuelve un string único formado por prefijo, '_' y un número

### cb.ctr()
* `Parámetros` 1. Nombre del controlador, 2. Nombre de la función, 3. Parámetro
* `Acción` Ejecuta una función de un controlador
* `Ejemplo` cb.ctr('test_controller', 'test_function', {a: 1, b: 2, c: 'tres'});

### cb.get()
* `Parámetros` 1. Tipo = 'view' || 'store' || 'controller' || 'component', 2. Nombre, 3. Dato a coger(opcional)
* `Return` Puede devolver un objeto, array o función según los parámetros que le pasemos
* `Ejemplo` cb.get('view', 'test_view', 'items');

### cb.getCmp()
* `Parámetros` 1. Puntero, xtype o elemento, 2. index (opcional)
* `Return` Devuelve el elemento html con las funciones jQuery y las funciones del componente
* `Ejemplo` cb.getCmp('button');

### cb.send()
* `Parámetros` 1. Nombre formulario html, 2. Nombre module, 3. Nombre store, 4. Callback function
* `Acción` Envía los datos de un formulario a un store
* `Ejemplo` cb.send('form_name', 'test_module', 'test_store', function(){ alert('Formulario enviado'); })

### cb.load()
* `Parámetros` 1. Tipo = 'view' || 'store' || 'controller' || 'component', 2. Nombre del modulo, 3. Nombre del archivo, 4. Variable para pasarle(opcional), 5. Callback function(opcional)
* `Acción` Carga un archivo del modulo
* `Ejemplo` cb.load('store', 'test_module', 'test_filename', {id: 3}, function(){ alert('Archivo cargado') })
* `Más información` En el nombre del archivo no se pone el subfijo View, Component o Store

### cb.loadAll()
* El funcionamiento es el mismo que cb.load(), con la diferencia que puedes cargar mas de un archivo en una sola llamada
* `Ejemplo`<br>
cb.loadAll([<br>
&nbsp;&nbsp;&nbsp;&nbsp;['store', 'test_module', 'test_filename'],<br>
&nbsp;&nbsp;&nbsp;&nbsp;['store', 'test_module', 'test_filename2']<br>
], function(){ alert('Todo cargado'); });

### cb.loadLineal()
* El funcionamiento es el mismo que cb.loadAll(), con la diferencia de que hará una consulta ajax por cada archivo que se quiera cargar, asegurando al 100% que los archivos serán cargados en orden.

### cb.define()
* `Parámetros` 1. Objeto con definiciones
* `Acción` Crea un controlador, store, vista o componente de vista
* `Ejemplos` [Controller](https://github.com/ci-bus/ci-bus/wiki/Controladores) [View](https://github.com/ci-bus/ci-bus/wiki/Vistas) Store

### cb.setDinamicValue()
* `Parámetros` 1. Objeto a modificar, 2. Nombre atributo, 3. Valor atributo, 4. Niveles
* `Acción` Modifica un valor en un objeto, a él y a sus items hasta X niveles definidos
* `Ejemplo` <br>cb.setDinamicValue({<br>
&nbsp;&nbsp;&nbsp;&nbsp;xtype: 'div',<br>
&nbsp;&nbsp;&nbsp;&nbsp;items: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xtype: 'div',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;items: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xtype: 'div'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}, 'padding', 20, 1)

* `Return` {<br>
&nbsp;&nbsp;&nbsp;&nbsp;xtype: 'div',<br>
&nbsp;&nbsp;&nbsp;&nbsp;padding: 20,<br>
&nbsp;&nbsp;&nbsp;&nbsp;items: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xtype: 'div',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;padding: 20,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;items: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xtype: 'div'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}

### cb.setMissingDinamicValue()
* `Info` Esta función es igual a `cb.setDinamicValue()` con la diferencia de que no reemplaza valores ya asignados

### cb.setValue()
* `Parámetros` 1. Elemento html o puntero, 2. Valor o elemento html
* `Acción` Si es un input aplica el valor como `value` sino, lo aplica como html
* `Ejemplo` cb.storeSet('#id-elemento', 'example')

### cb.setConfig()
* `Parámetros` 1. Nombre config, 2. Valor config
* `Acción` Guarda un valor de configuración hasta que se recarga la página
* `Ejemplo` cb.setConfig('lang', {title: 'Español', sg: 'es'})

### cb.getConfig()
* `Parámetros` 1. Nombre config, 2. Nombre subconfig (opcional)
* `Acción` Devuelve un valor de configuración
* `Ejemplo` cb.getConfig('lang', 'sg')

### cb.delConfig()
* `Parámetros` 1. Nombre config, 2. Nombre subconfig (opcional)
* `Acción` Elimina un valor de configuración
* `Ejemplo` cb.delConfig('lang')

### cb.render()
* `Parámetros` 1. Objeto (view), 2. Callback function
* `Acción` Renderiza las definiciones de los items y ejecuta la callback function al terminar
* `Ejemplo` cb.render({items: {renderTo: 'body', text: 'Prueba'}}, function(){ alert('rendered');})

### cb.extend()
* `Parámetros` 1. Objeto , 2. Objeto
* `Acción` Extiende un objeto a `solo 1 nivel`
* `Ejemplo` cb.extend({a: 1, b: 1}, {b: 2})
* `Return` {a: 1, b: 2}

### cb.clone()
* `Parámetros` 1. Objeto o array
* `Acción` Clona un objeto o array
* `Ejemplo` cb.clone({xtype: 'button', text: 'Search'})
* `Return` El mismo objeto o array clonado

### cb.cloneObject()
* `Parámetros` 1. Objeto
* `Acción` Clona un objeto
* `Ejemplo` cb.cloneObject({xtype: 'div', text: 'Prueba'})
* `Return` El mismo objeto clonado

### cb.cloneArray()
* `Parámetros` 1. Array
* `Acción` Clona un array
* `Ejemplo` cb.cloneArray(['uno', 'dos', 'tres'])
* `Return` El mismo array clonado

### cb.common_prop()
* `Parámetros` 1. Elemento html o puntero, 2. Objeto (propiedades)
* `Acción` Aplica propiedades a un elemento como border, padding, listener...
* `Ejemplo` cb.common_prop('#id-elemento', {background: 'red', click: function(){alert('oks');}})
* `Return` El elemento o puntero
* `Info` Listado de propiedades comunes

### cb.strpos()
* `Parámetros` 1. Texto, 2. Palabra
* `Acción` Busca una palabra en un texto
* `Ejemplo` cb.strpos('Esto es un texto', 'un')
* `Return` Posición de la palabra en el texto o false si no la encuentra

### cb.enable()
* `Parámetros` 1. Elemento html o puntero
* `Acción` Elimina el attributo disable
* `Ejemplo` cb.enable('#input-test')

### cb.disable()
* `Parámetros` 1. Elemento html o puntero
* `Acción` Añade el attributo disable
* `Ejemplo` cb.disable('#input-test')

### cb.sto()
* `Parámetros` 1. function, 2. time (millisecond)
* `Acción` setTimeout()
* `Ejemplo` cb.sto(function(){alert('oks')}, 2000)

### cb.popup()
* `Parámetros` 1. Objeto (Definiciones para el popup)
* `Acción` Crea un panel como un popup
* `Ejemplo`<br>
cb.popup({<br>
&nbsp;&nbsp;&nbsp;&nbsp;type: 'success',<br>
&nbsp;&nbsp;&nbsp;&nbsp;effect: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;type: 'flipin',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vel: 'fast',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dire: 'down'<br>
&nbsp;&nbsp;&nbsp;&nbsp;},<br>
&nbsp;&nbsp;&nbsp;&nbsp;offsetTop: 100,<br>
&nbsp;&nbsp;&nbsp;&nbsp;css: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'max-width': 400<br>
&nbsp;&nbsp;&nbsp;&nbsp;},<br>
&nbsp;&nbsp;&nbsp;&nbsp;items: [{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xtype: 'head',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;css: {'min-height': 40},<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;items: [{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xtype: 'span',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;glyphicon: 'remove',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cls: 'pull-right',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;css: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cursor: 'pointer',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'padding-top': 4<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;listener: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;click: function(){<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cb.effect($(this).parent().parent(), {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;type: 'flipout',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dire: 'up',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fn: function(){<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$(this).parent().remove();<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;});<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xtype: 'div',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;size: 19,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;html: 'Titulo popup',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cls: 'text-center'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}]<br>
&nbsp;&nbsp;&nbsp;&nbsp;},{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;xtype: 'body',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;html: 'Contenido popup'<br>
&nbsp;&nbsp;&nbsp;&nbsp;}]<br>
})

### cb.verticalCenter()
* `Parámetros` 1. Elemento html o puntero, 2. Numero Offset
* `Acción` Aplica un margin-top para que el objeto se muestre centrado verticalmente
* `Ejemplo` cb.verticalCenter('#id-capa-test', 100)

### cb.effect()
* `Parámetros` 1. Elemento html o puntero, 2. Objeto con configuración
* `Acción` Aplica un efecto de entrada o salida según la configuración
* `Ejemplo`<br>
cb.effect('#id-capa-a-animar', {<br>
&nbsp;&nbsp;&nbsp;&nbsp;type: 'flipout',<br>
&nbsp;&nbsp;&nbsp;&nbsp;dire: 'down',<br>
&nbsp;&nbsp;&nbsp;&nbsp;fn: function(){<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$(this).remove();<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
});<br>

* `Configuraciones aceptadas`<br>
`type` : 'fadein' || 'fadeout' || 'flipin' || 'flipout'<br>
`dire` : 'up' || 'right' || 'down' || 'left'<br>
 `vel` : 'fast' || 'slow' || Milisegundos<br>
 `fun` : function(){ alert('end'); }<br>

### cb.fileUpload(file, module, store, progessbar, vals, callback)
* `Parámetros`<br>
1. Elemento html o puntero a file input,<br>
2. String nombre módulo,<br>
3. String nombre Store,<br>
4. String puntero a un progressbar (opcional),<br>
5. Object valores que se pasan al Store (opcional),<br>
6. Función Callback (opcional)
* `Acción` Envía un archivo a un Store pudiendo mostrar el progreso en un progressbar y pasarle valores 'extras'<br>
#### `Ejemplo subida de una imagen`<br>
* `Form View`<br>
{<br>
&nbsp;&nbsp;&nbsp;&nbsp;xtype: 'input',<br>
&nbsp;&nbsp;&nbsp;&nbsp;type: 'file',<br>
&nbsp;&nbsp;&nbsp;&nbsp;listener: {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;change: function(evt){<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;var file = evt.target.files[0];<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(file && file.type && file.type.substr(0, 5)=='image')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cb.setConfig('temp_image_file', file);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;var tgt = evt.target || window.event.srcElement,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;files = tgt.files;<br>
				<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (FileReader && files && files.length) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;var fr = new FileReader();<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fr.onload = function () {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$('#id-img-to-show').attr('src', fr.result);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fr.readAsDataURL(files[0]);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}else{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;alert('Imagen no válida');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>

* `Action function Controller`<br>
cb.fileUpload(cb.getConfig('temp_image_file'), 'nombre_modulo', 'nombre_store', '#id-prog-fileupload', {action: 'fileupload'}, function(r){<br>
&nbsp;&nbsp;&nbsp;&nbsp;if(r == 'true'){<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$('#id-prog-fileupload').find('.progress-bar').css('width', '100%');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;alert('subido ok');<br>
&nbsp;&nbsp;&nbsp;&nbsp;}else{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$('#id-prog-fileupload').css('display', 'none').find('.progress-bar').css('width', '0%');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;alert('error');<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
});<br>

* `Save file Store`<br>
if($data['action'] == 'imageupload'){<br>
&nbsp;&nbsp;&nbsp;&nbsp;if($_FILES['file']){<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(copy($_FILES['file']['tmp_name'], $_FILES['file']['name'])){<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;die('true');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}else{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;die('false');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>

### cb.isNode()
* `Parámetros` 1. Objeto
* `Return` True si es un nodo, false si no lo es

### cb.isElement()
* `Parámetros` 1. Objeto
* `Return` True si es un elemento html, false si no lo es

### cb.getStore()
* `Parámetros` 1. Nombre del store, 2. Nombre del field (opcional)
* `Return` Sin field devuelve el store con sus funciones, con field devuelve los datos.

### cb.getView()
* `Parámetros` 1. Nombre de la vista, 2. Nombre de la propiedad (opcional)
* `Return` Devuelve la vista o su propiedad

### cb.getController()
* `Parámetros` 1. Nombre del controlador, 2. Nombre de la propiedad o función (opcional)
* `Return` Devuelve el controlador o su propiedad

### cb.getComponent()
* `Parámetros` 1. Nombre del componente personalizado, 2. Nombre de la propiedad (opcional)
* `Return` Devuelve el componente o su propiedad

### cb.fetchFromObject()
* `Parámetros` 1. Objeto, 2. String Propiedades
* `Return` Devuelve la propiedad de un objeto
* `Ejemplo` cb.fetchFromObject({a: {b: {c: 'test'}}}, 'a.b.c'); // Devuelve 'test'

### cb.putToObject()
* `Parámetros` 1. Objeto, 2. Datos, 3. String Propiedades
* `Return` Devuelve el objeto con los datos seteados
* `Ejemplo` cb.putToObject({a: {b: {c: null}}}, 'test', 'a.b.c'); // Devuelve {a: {b: 'test'}}

### cb.deleteToObject()
* `Parámetros` 1. Objeto, 2. String Propiedades
* `Return` Devuelve el objeto con la propiedad eliminada
* `Ejemplo` cb.deleteToObject({a: {b: {c: 'test'}}}, 'a.b.c'); // Devuelve {a: {b: {}}}

### Ci-bus trae jQuery integrado y también contamos con sus funciones [jQuery documentación](https://api.jquery.com)<br>