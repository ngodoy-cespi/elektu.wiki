Cuando se construye el war se debe:
1. Crear una nueva carpeta dentro de "src/main/resources/migration" con el nombre "migration-to-{{numero de version a la que se migra}}".

2.  Crear dentro de la carpeta del paso 1 un archivo sql con el nombre "V{{año}}.{{mes}}.{{dia}}.{{hora}}.{{minutos}}__U_{{numero de version a la que se migra}}_Version_Change.sql".

3. Dentro del archivo se redacta la consulta:
                                              ```
                                                 UPDATE parametroglobal
                                                 SET valor='{{numero de version a la que se migra}}'
                                                 WHERE nombre='version'; 
                                              ```

4. Una ves resuelto el paso 3 se debe ir a el archivo "aplication.properties" hubicado en "src/main/resources/migration" y modificar los valores de las propiedades "jdbc.url" y "hibernate.default_schema" por "jdbc:postgresql://localhost:5432/elektu" y "elektu_test" respectivamente.

5. Por ultimo hacer click-boton-derecho sobre el proyecto y seleccionar export->War file. En destination elegir la carpeta donde se genera el war y precionar "Finish".