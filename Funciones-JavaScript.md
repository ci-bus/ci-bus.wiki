# **Funciones JavaScript Ci-bus**

### cb.autoname()
* `Parámetros` Ninguno
* `Return` Devuelve un string único formado por 'autoname_' y un número

### cb.ctr()
* `Parámetros` 1 Nombre del controlador, 2 Nombre de la función, 3 Parámetro
* `Acción` Ejecuta una función de un controlador
* `Ejemplo` cb.ctr('test_controller', 'test_function', {a: 1, b: 2, c: 'tres'});

### cb.get()
* `Parámetros` 1 Tipo = 'view' || 'store' || 'controller' || 'component', 2 Nombre, 3 Dato a coger(opcional)
* `Return` Puede devolver un objeto, array o función según los parámetros que le pasemos
* `Ejemplo` cb.get('view', 'test_view', 'items');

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
* `Ejemplo` cb.loadAll([<br>
&nbsp;&nbsp;&nbsp;&nbsp;['store', 'test_module', 'test_filename'],<br>
&nbsp;&nbsp;&nbsp;&nbsp;['store', 'test_module', 'test_filename2']<br>
], function(){<br>
&nbsp;&nbsp;&nbsp;&nbsp;alert('Todo cargado');<br>
});