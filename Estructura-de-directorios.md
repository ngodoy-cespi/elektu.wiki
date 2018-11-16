### Estructura de directorios de una aplicación IONIC 3

* **tslint.json**: Es un archivo de configuración de typescript.

* **tsconfig.json**: Nos muestra la configuración que va a utilizar typescript para pasar nuestro código a ECMAscript.

* **readme.md**: Archivos para especificar textualmente una descripción que es lo que contiene nuestra aplicación, y tips de configuraciónes para el lector, etc. Utilizado mucho en gitHub.

* **package.json**:  Tenemos dependencias, información del proyecto y scripts (por ejemplo podemos redefinir los scripts de ‘clean’, ‘build’).

* **ionic.config.json**: Para configurar nuestra aplicación si vamos a subir nuestra aplicación a una plataforma de desarrollo IONIC.

* **config.xml**: Contiene parámetros que se utilizan para la construcción de las aplicaciones nativas. Usada por ejemplo, cuando vamos a empaquetar la aplicación para luego subirla a los markets. “Viene a ser el manifest.xml en una aplicación Android”.

* **.gitignore**: Se guardan las carpetas que no queremos que se fije git cuando se realizan cambios.

* **www**: Aquí se va a guardar el código compilado de nuestra aplicación para que cuando levantemos el servidor se vea en el navegador (No es nuestra aplicación que vamos a publicar) / (En IONIC 2, esta carpeta no existe, está todo en SRC).

* **/Node_modules**: Se alojan todos los módulos que necesita nuestra aplicación y nos hemos descargado. Algunos son los iniciales (que están definidos en el package.json).

* **/Resources**: Recursos como el icono de la aplicación y se puede dividir en carpetas de Android y IOs para almacenar la información perteneciente en cada caso.

* **/SRC**:
* * **service-worker.js**: Es una nueva tecnología, que lo que nos permite, en escencia es crear una especie de hilo de ejecución en nuestra aplicación, de modo que podamos estar ejecutando por ejemplo 2 hilos de nuestra aplicación escita con javascript.
* * **Manifest.json**: Configuración de inicio para nuestro buscador en google (Información que usará el navegador cuando abra).
