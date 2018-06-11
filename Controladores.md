__[ Información sobre controladores ]__

Los controladores se encuentran en la carpeta controller, dentro de la carpeta del modulo y debe ser un .js

`module/test/controller/test.js`

    cb.define({
        xtype: 'controller',
        name: 'test',

        onload: function(){
            alert('Controlador cargado');
        }
    })

Para que este controlador sea el que cargue por defecto hay que editar `/core/config.php`

Para cargarlo manualmente añade a la url de ci-bus `/nombre_del_modulo`, por defecto cargará el controlador que se llama igual que el módulo

La función __onLoad__ se ejecuta cuando el controlador ha sido cargado, __es buen momento para cargar store y view__

Para cargar vistas podemos usar la función load de ci-bus

    cb.load('view', 'test', 'test', function(){
        alert('Vista cargada');
    })

Info parámetros

`1º = 'view', 'controller', 'store' o 'component'`

`2º = 'nombre_del_modulo'`

`3º = 'nombre_del_archivo'`

`4º = función callback`

Para cargar varias vistas, stores, etc al mismo tiempo ejecutar

    cb.loadAll([
        ['store', 'test', 'test'],
        ['view', 'test']
    ], function(){
        alert('Store y view cargado');
    });

Si no se pasa ningún parámetro para el nombre del archivo (3º parámetro) por defecto toma el nombre del modulo.

Dentro del controlador puedes definir todas las funciones que quieras

    cb.define({
        xtype: 'controller',
        name: 'test',

        onload: function(){
            alert('Controlador cargado');
        },

        persof1: function(){
            alert('persof1');
        },

        persof2: function(){
            alert('persof2');
        }
    })

Para ejecutar una función dentro de un controlador, por ejemplo cuando hacemos click en un botón, ejecuta

`cb.ctr('test', 'persof1')`

Info parámetros

`1º = 'nombre_del_controlador'`

`2º = 'nombre_de_la_funcion'`

`3º = 'parametros'`