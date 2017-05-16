Imaginemos que queremos crear una app que se llama **test**

__[ Creación de carpetas ]__

Crear una carpeta llamada test en `/module/`

Crea las carpetas controller, view, component y store dentro de test

`/module/test/controller`
`/module/test/store`
`/module/test/view`
`/module/test/view/component`

__[ Controller ]__

Dentro de controller crea un archivo .js que será un controlador, contendrá todas las funciones javascript necesarias y se ocupará de tareas como cargar vistas, stores y enviar datos de formularios.

`/module/test/controller/test.js`

__[ View ]__

Dentro de view crea un archivo .js que será una vista, éstas contienen las definiciones de componentes que al ser cargadas se convierten en elementos html

`/module/test/view/testView.js`

__[ Store ]__

Dentro de store crea un archivo .php que será un store, podrá hacer consultas a la base de datos y devolver los datos para ser leídos por el controlador y las vistas.

`/module/test/store/testStore.php`

__[ Component ]__

Dentro de view/component crea un archivo .js que será un component, si hay un elemento como un marco para imagenes muy utilizado en toda la app se puede crear un component para que el código sea reutilizable

`/module/test/view/component/testComponent.js`
