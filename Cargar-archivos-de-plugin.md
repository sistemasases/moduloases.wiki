Moodle provee un sistema de gestion de archivos propios para los distintos modulos, plugins o bloques que existen en su ecosistema, estos archivos pueden importarse sea desde el PC de cada usuario moodle o bien de los distintos recursos a los que moodle puede conectarse (actualmente google drive y dropbox).

Para ver información detallada de el File API de moodle visita [la siguiente URL](https://docs.moodle.org/dev/File_API).

Para efectos del block ases, hay dos momentos en los que se desea conectar con dicha API, al momento de guardar los archivos y al momento de recuperarlos por medio de una URL.

Para guardar los archivos, por el momento se estan usando los formularios de moodle, los cuales implementan funcionalidades especificas para almacenamiento de archivos, como puede verse en el formulario de actualizacion de   [imagen de suario](https://github.com/sistemasases/moduloases/blob/master/classes/mdl_forms/user_image_form.php), donde se hace uso de el campo de tipo filepicker, para mas información acerca de Form API visita [el siguiente enlace.](https://docs.moodle.org/dev/Form_API).

Un ejemplo de el manejo logico visto de manera bastante básica que moodle le permite gestionar a un bloque o plugin es el siguiente
<pre>
block_ases/ 
   --file_area
       --unique_item_id(user_id)
           image.png
       --unique_item_id(user_id)
           image.png
       --unique_item_id(user_id)
           image.gift
    --custom_file_area1/
    ...
    --custom_file_areaN
</pre>
Para almacenar un archivo se necesita conocer el nombre de el plugin, el contexto de el plugin y en que file area se desea almacenar, ademas se debe conocer un identificador unico de item el cual le de nombre a la carpeta (logica) en la cual se va a almacenar.

Por ejemplo, si se desea adicionar una imagen de usuario para el usuario con id 8000 el codigo seria el siguiente:
```php
file_save_draft_area_files($form_data->imagefile, $contextblock->id, 'block_ases', 'profile_image', $ases_user_id);
```
 Donde image file es una imagen obtenida de un formulario enviado por el usuario, ```$contextblock->id``` es el contexto del bloque ases, ```profile_image``` es el file area de las imagenes de usuario y por ultimo el identificador unico es el id de el usuario ases, para ver un ejemplo real de como almacenar un archivo visite [visite ](https://github.com/sistemasases/moduloases/blob/master/view/edit_user_image.php).

Para servir los archivos se debe editar la funcion `block_ases_pluginfile` [lib](https://github.com/sistemasases/moduloases/blob/master/lib.php) de el bloque ases, donde lo que restaria por hacer seria adicionar el nombre de el file area a el array `$file_areas`, si desea hacer una validacion exaustiva para el acceso a ciertas file areas debe escribir la validacion de acceso y llamarlo dentro de el metodo `block_ases_pluginfile`.

Para obtener los archivos debe seguir el formato de URL similar al siguiente ejemplo (se detalla en la pagina de File API de moodle).
 ```php
$CFG->wwwroot/pluginfile.php/$forumcontextid/mod_forum/post/$postid/image.jpg
```
 o usar la función `make_pluginfile_url` tal y como se muestra en el metodo `get_URL_profile_image` de [AsesUser](https://github.com/sistemasases/moduloases/blob/master/classes/AsesUser.php).

Adicionalmente tenga en cuenta que existen más formas de almacenar items y de publicarlos (no esta limitado a moodle forms y crear y visualizar no son las unicas funciones que existen sobre los archivos), este documento no intenta cubrir todas las posibles funcionalidades de moodle File API y se hace mension de los limitantes de esta corta explicacion.
