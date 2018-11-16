### ANGULAR2: ERROR – CAN’T BIND TO ‘NGFOROF’ SINCE IT ISN’T A KNOWN PROPERTY

Se quiere usar una directiva como *ngFor, pero no se tiene importado en el módulo hijo algo que lo entienda. Para eso se necesita el módulo “BrowseModule” que debe ser declarado solo una vez en el módulo principal, y el hijo no lo puede tener porque estaría 2 veces. Los hijos deben importar el “**CommonModule**” dentro de su módulo.

### Uncaught Error: Cannot find module "."

Al parecer esto se debe a que en el build quedó algo mal apuntado o está con una caché vieja, en mi caso lo resolví con un “npm cache verify”.