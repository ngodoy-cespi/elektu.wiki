### Páginas

Las aplicaciones en IONIC 3 están basadas en páginas (pages), éstas se crean con el comando "**ionic g page NombreDeLaPagina**" por el cuál se genera un conjunto de archivos relacionados los cuales tienen distintas tareas.

* **NombreDeLaPagina.ts** --> Contiene el código de typescript para el comportamiento de la página.
* **NombreDeLaPagina.sass** --> Contiene los estilos que se aplican localmente a esa página.
* **NombreDeLaPagina.html** --> Contiene la estructura html de la página.
* **NombreDeLaPagina.module.ts** --> Contiene las importaciones de clases y módulos que usará la página, por ejemplo a la hora de renderizar html. Si por ejemplo se quiere utilizar una componente desde una página, se debe importar la misma en éste archivo, por lo general los módulos de las páginas serán módulos hijos que luego debe importarse desde el módulo padre "app.module.ts".

### Uso de componentes Angular en páginas ionic

La aplicación IONIC básicamente se define en páginas, pero también se pueden definir componentes como en Angular, en este caso las mismas se crean con el comando "**ionic g component NombreDeLaComponente**". Cuando se realiza esto, se genera (además de los archivos html, sass y .ts) un archivo llamado "_components.module.ts_", en este módulo se pueden definir e importar todos los módulos que se van a usar desde las componentes y exportar todo eso como un paquete que "represente a las componentes" llamado ComponentsModule (Puede ser cualquier nombre, pero este es por defecto). Cuando se quiera utilizar cierta componente desde una página, para que la pueda reconocer hay que importar desde el módulo de esa página, el "ComponentsModule" y ponerlo en la sección de "imports".

El flujo sería:
1. Creo componentes.
1. Las exporto por el ComponentsModule.
1. Importo las componentes desde el page.module de las páginas que las quieran usar.
1. Exporto los módulos de las páginas (por ejemplo con el nombre "MiPageModule").
1. Importo los módulos de las páginas desde el módulo raíz "app.module.ts" en la sección de imports.

Cuando generamos una página, se genera su propio módulo, ese módulo es hijo del appmodule.
Una cosa a considerar con esto es que si tenemos una declaración en el módulo principal de la página, no vamos a estar habilitados para acceder a una página de modo lazy loaded.

### Navegación

A diferencia de lo que usamos en Angular con un módulo de rooteo, la forma de navegación en IONIC (Hasta la versión 3, porque para ionic 4 se va a usar la misma idea que Angular) es a través de una “pila de navegación”. Cuando se crea una nueva página, en el archivo "miPagina.ts" tenemos que en el constructor se inyecta un NavController, éste es usado para navegar, por lo que si queremos ir desde una página a otra, hacemos algo como: “_this.navCtrl.push(otrapágina)_”. También se pueden agregar parámetros y desde la otra página recibirlos en el constructor.
Para enviar parámetros es similar, el emisor tendría algo como:

`this.navCtrl.push(ConcursanteDetallePage, { elementoVotable: elementoVotable }).catch((error: any) => {
console.log('Didn't set nav root: ${error}');
});`

Y el receptor algo como:

`constructor(public navCtrl: NavController, public navParams: NavParams) {
this.elementoVotable = navParams.get('elementoVotable');`

### ¿Cómo se puede hacer para realizar la redirección cuando la acción la quiero tomar desde una componente en lugar de una página?

 Bueno, en este caso es tan simple como importar e inyectar el NavController de 'ionic-angular' en el constructor de la componente y usarlo como cualquier página. 

### ¿Cómo puedo utilizar los tags de ionic desde una componente angular?

Este es un claro ejemplo del uso del archivo componentsModule en modo "importación" en vez de "exportación", supongamos que tengo la componente que contiene un mapa AGM, y quiero que ese mapa tenga marcadores que muestren los cards de ionic, bueno lo que tengo que hacer es ir al components.module.ts y en la sección "imports" especificarle "IonicModule.forRoot(MiComponenteMapa)", de esa manera el componente va a conocer los tags como `<ion-card>`, etc.

### ¿Cómo utilizar una página (page) de ionic dentro de otra página de ionic?

Por ejemplo podemos considerar una página contenida y una página contenedora, la página que va a ser contenida debe exportar su selector desde su módulo en el arreglo de " exports:[contenidaPage]", la página contenedora va a tener el selector de la que quiere contener y debe declarar en el arreglo "imports:[contenidaModule]" de su módulo el módulo correspondiente a la pagina que va a importar (contener).

### Utilización de firebase y login social

En el caso de elektu PWA tuvimos que pensar en el login social nuevamente, pero ya que teníamos el enfoque de arrancar de cero con esta tecnología, se optó por experimentar servicios que provee la plataforma de desarrollo de google **Firebase**, los servicios utilizados no fueron todos sino algunos, mas específicamente: autenticación, hosting, funciones y messaging.

A grandes rasgos, lo que hicimos fue configurar la autenticación de firebase, seguir los pasos para obtener credenciales con los proveedores de Google, Facebook y por email (aunque al final éste último no lo usamos), y una vez que obtenemos credenciales de un "usuario autenticado" por medio de estos proveedores, fusionamos la información en una clase que implementa el "user" de firebase y los atributos del usuario de nuestro modelo elektu, de este modo tenemos una especie de "usuario super poderoso" que concentra toda la información de credenciales provistas con firebase y la de nuestro backend.