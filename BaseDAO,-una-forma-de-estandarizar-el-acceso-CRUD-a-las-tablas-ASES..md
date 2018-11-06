## Estado actual

Moodle ofrece una manera sencilla y rápida para acceder a la base de datos, sin embargo el echo de que sea un acceso sencillo y rápido es solo cierto si el acceso a la base de datos se utilizara en contadas veces, y no se necesitara un tratamiento de los datos obtenidos de la BD demasiado elaborado, ni una validación exhaustiva de dichos datos.

## Problemática
Si se obtienen en un momento dado todos los registros de la tabla talentospilos_usuario usando los métodos ofrecidos por moodle, no existe forma de inferir que atributos dicho objeto tendrá, lo que implica un conocimiento por parte de el desarrollador muy amplio de que columnas tiene cada tabla de la base de datos, o bien una permanente consulta de el esquema de la base de datos para ver que columnas tiene una tabla particular .

Si se tiene en un momento dado un objeto que se quiere almacenar en la tabla talentospilos_usuario, usando los métodos ofrecidos por moodle, esto es sencillo y rápido siempre y cuando el objeto sea completamente válido para ser almacenado, si hay algo que va mal, los metodos por defecto indicaran que existe un problema con la base de datos y hará falta un proceso de debugeo que implica mirar logs de el sistema o activar el modo desarrollador, lo cual no es presisamente util si se quieren subir datos de forma masiva (usando csv por ejemplo) o si se quiere hacer un API para crear registros en la base de datos.

## Solución 

