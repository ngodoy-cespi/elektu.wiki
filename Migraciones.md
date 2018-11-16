Cuando se crean nuevas migraciones se debe tener en cuanta las siguientes cosas:

1. Las consulta que se desean realizar deben ir en un archivo nuevo cuyo nombre siga la nomenclatura "V{{año}}.{{mes}}.{{dia}}.{{hora}}.{{minutos}}__{{Inicial de la accion que se desea realizar (Update, Insert, Create, etc)}}_{{numero de version a la que se migra}}_{{Nombre que el archivo}}.sql".

2. Se recomienda siempre hacer una Dump del schema antes de correr todas las consultas nuevas. En caso de fallo es mucho mas sencillo volver al estado anterior haciendo un import del scheme exportado.

**Importante:** En caso de que algunos de los digitos en el nombre del archivo sql sea unico, se debera anteponer un 0 al numero, por ejemplo: V2018.11.**01**.18.24__C_2.3_Algo.sql