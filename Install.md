1. Abre un terminal o cmd y ejecuta: `git clone https://github.com/ci-bus/ci-bus.git`<br>o descarga el .zip desde [https://github.com/ci-bus/ci-bus](https://github.com/ci-bus/ci-bus)

2. Copia o descomprime el contenido del .zip en una carpeta de tu servidor local o web

3. Todas las consultas al framework pasan por index.php, esto se hace con el archivo .htaccess, por defecto viene preparado para que funciones si el framework se encuentra en **(servidor local o web)/ci-bus/**
Si lo tienes en otra carpeta deberás editar el **.htaccess** para que funcione, sino la página quedará en blanco.

4. Configura la base de datos mysql, controlador que carga por defecto, título de la página y otras configuraciones opcionales en el archivo **/core/config.php**

5. Abre un terminal o cmd, apunta a la carpeta ci-bus y ejecuta **bower install** para instalar jquery, bootstrap y otras librerías necesarias