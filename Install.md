1. Descargar el .zip con el contenido del framework [Click aquí para descargar](https://www.gotorave.com/ci-bus.zip)

2. Descomprime el contenido del .zip en una carpeta de tu servidor local o web

3. Todas las consultas al framework pasan por index.php, esto se hace con el archivo .htaccess, por defecto viene preparado para que funciones si el framework se encuentra en **(servidor local o web)/ci-bus/**
Si lo tienes en otra carpeta deberás editar el **.htaccess** para que funcione, sino la página quedará en blanco.

4. Configura la base de datos mysql, controlador que carga por defecto, título de la página y otras configuraciones opcionales en el archivo **/core/config.php**

5. Abre un terminal o cmd, apunta a la carpeta ci-bus y ejecuta **bower install** para instalar jquery y bootstrap