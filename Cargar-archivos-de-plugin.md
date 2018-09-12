Moodle provee un sistema de gestion de archivos propios para los distintos modulos, plugins o bloques que existen en su ecosistema, estos archivos pueden importarse sea desde el PC de cada usuario moodle o bien de los distintos recursos a los que moodle puede conectarse (actualmente google drive y dropbox).

Para ver información detallada de el File API de moodle visita [la siguiente URL.](https://docs.moodle.org/dev/File_API).

Para efectos del block ases, hay dos momentos en los que se desea conectar con dicha API, al momento de guardar los archivos y al momento de recuperarlos por medio de una URL.

Para guardar los archivos, por el momento se estan usando los formularios de moodle, los cuales implementan funcionalidades especificas para almacenamiento de archivos, como puede verse en el formulario de actualizacion de   [imagen de suario](https://github.com/sistemasases/moduloases/blob/master/classes/mdl_forms/UserImageForm.php)