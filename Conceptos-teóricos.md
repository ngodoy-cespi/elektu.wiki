IONIC es un framework que, entre otras cosas, sirve para evitar programar de manera nativa las aplicaciones, es decir, no tener que programar una aplicación en Java para Android y al mismo tiempo en Objective C para iOS, sino que se puede programar con tecnologías web como html, css y javascript (AngularJS).

Las apps web, tienen la limitación que nos dé el navegador que estemos usando sobre el dispositivo para acceder a utilidades propias del teléfono como ciertos sensores, que sí pueden accederse a través de apps nativas, por ejemplo grabar, cambiar archivos, etc.
Por otro lado las aplicaciones nativas tienen la capacidad de aprovechar todas esas características, pero como inconveniente, tenemos que cada dispositivo necesita ser programado en con herramientas y lenguajes particulares, dependiendo del SO.

Aplicación Hibrida es aquella que tiene una parte nativa y una parte WEB.
 La parte nativa será un contenedor para poder desplegar un navegador a través de la herramienta “**apache cordova**” que nos va a ayudar a interactuar con el SO a través de su plataforma. Apache cordova finalmente nos mostrará nuestra aplicación escrita en html, css y js.

Volviendo a IONIC, podemos decir que una aplicación IONIC es una aplicación web que hace uso de apache cordova para interactuar con el SO de los dispositivos. De este modo la aplicación se escribe solo una vez, y no hay que hacerlo para cada SO en el que queremos que se despliegue.
