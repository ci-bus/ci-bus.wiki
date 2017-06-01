# **Funciones JavaScript**

### cb.autoname()
* `Parámetros` Ninguno
* `Return` Devuelve un string único formado por 'autoname_' y un número

### cb.ctr()
* `Parámetros` 1 Nombre del controlador, 2 Nombre de la función, 3 Parámetro
* `Return` No devuelve nada
* `Acción` Ejecuta una función de un controlador
* `Ejemplo` cb.ctr('test_controller', 'test_function', {a: 1, b: 2, c: 'tres'});

### cb.get()
* `Parámetros` 1 Tipo = 'view' || 'store' || 'controller' || 'component', 2 Nombre, 3 Dato a coger(opcional)
* `Return` Puede devolver un objeto, array o función según los parámetros que le pasemos
* `Ejemplo` cb.get('view', 'test_view', 'items');