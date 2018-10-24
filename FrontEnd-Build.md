Para construir la carpeta para deployar en el servidor deben:
1.  entran en src/services/aplication-properties-service/aplication-properties-service.ts 
   y descentar la primera "url" y comentar la segunda.

2.  ejecutar el comando npm run-script deploy-test (para el ambiente de test) 
   o npm run-script deploy-prod (para el ambiente de produccion)

3.  copiar la carpeta dentro de webapps de tomcat

### Nota: Si lo van a deployar en su tomcat local omitan el paso 1.
***
Para mas informacion sobre el build hacer click [Aqui](https://angular.io/guide/deployment)