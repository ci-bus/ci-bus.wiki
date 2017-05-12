1. Descargar el .zip con el contenido del framework

[Click aquí para descargar](https://www.gotorave.com/ci-bus.zip)

2. Descomprime el contenido del .zip en una carpeta de tu servidor local o web

3. Todas las consultas al framework pasan por index.php, esto se hace gracias al archivo .htaccess, por defecto viene preparado para que funciones si el framework se encuentra en (servidor local o web)/ci-bus/
Si lo tienes en otra carpeta deberás editar el .htaccess para que funcione, sino la página quedará en blanco.

`RewriteRule ^(.*)$ _**/ci-bus**_/index.php?/$1 [L]`

4. Configuración base de datos, controlador que carga por defecto, título de la página y otras configuraciones se encuentran en /core/config.php

Con todo esto ya tendremos ci-bus preparado para desarrollar.