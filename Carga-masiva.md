# Carga masiva centralizada
## Conocimientos previos necesarios
- Ases API
- Ases DAO
- Herencia PHP
> Pede visitar el siguiente [enlace](http://php.net/manual/es/language.oop5.inheritance.php)
- Namespaces PHP
> Pueve visitar el siguiente enlace [enlace](http://php.net/manual/es/language.namespaces.php)
## Contenido
- La vista de carga masiva.
La carga masiva, antes de enviar cualquier la información tiene una vista simple semejante a la siguiente:
![Carga masiva](http://imgur.com/HBEluGIl.png)<br/>
Esta compuesta por un formulario de selección de el archivo y un select, para elegir que carga masiva se va a ejecutar.
Una vez se envian los datos, una vista compuesta de los datos y de los mensajes aparece.
## Datos
![Datos](http://imgur.com/iFOu8P4l.png)<br/>
Cuando hay un error especifico de campo, este sera resaltado(en este caso verde, y un mensaje de error aparecera al pasar sobre dicho campo. La fila también sera resaltada y se podra filtar por filas erradas.

## Mensajes
![Mensajes](http://imgur.com/BMDuNQel.png)<br/>
Los errores, advertencias y ejecuciones exitosas seran mostrados en esta sección.
Si ha habido algun error, ningun dato sera almacenado en la base de datos, si todo ha ido bien, se guardaran los datos y se mostrara en la lista de Operaciones exitosas. 
**La existencia de warnings en ningún momento detiene el guardado de datos**
- Registro de endpoints (url de api, ejemplo: /cargar_usuarios_ases) <br>
Para adicionar un nuevo endpoint, se debe modificar el ** archivo ** añadiendo una constante de cual sera el nombre de la ruta, y cual sera el nombre a mostrar para esta carga masiva.
<br>
Por ejemplo, queremos crear una carga masiva llamada **cargar_historia_academica**, entonces es necesario crear una constante que contenga dicho nombre, el cual servirá de ruta http para el guardado de datos, y añadir el nombre para mostrar en el **select** visto en la imágen 1.
**archivo.php** quedaria de la siguiente forma, suponiendo que ya existia una carga masiva para **ases_user** :

```php
<?php
namespace mass_management\endpoints;

const CARGA_ASES_USER = 'ases_user';
const CARGA_HISTORIA_ACADEMICA = 'cargar_historia_academica';

function get_options() {
    return [
        array(
            'display_name'=>'Carga usuarios ASES',
            'route' => CARGA_ASES_USER
        ),
        array(
            'display_name' => 'Carga historial academicademico',
            'route' => CARGA_HISTORIA_ACADEMICA
        )
    ];
}
```

Con esto garantizamos que el endpoint se muestre en el select apreciado en la imágen 1 con la lista de cargas masivas, asicionalmente la variable CARGA_HISTORIA_ACADEMICA servirá para seleccionar el controlador en backend que se encargará de recibir el archivo csv y almacenarlo.


- Selector de controladores para cada endpoint

En el archivo **receive_csv.php** se debe adicionar la entrada a la API (dado que la carga masiva esta echa para funcionar asincronamente) en la cual se procesará el archivo.
```php
$api = new BaseAPI();
$carga_ases_user = \mass_management\endpoints\CARGA_ASES_USER;
$carga_historia_academica = \mass_management\endpoints\CARGA_HISTORIA_ACADEMICA;
$api->post("$carga_ases_user/:cohort_id/:instance_id", function($args) {
    $estado_ases_csv_manager = new EstadoAsesEIManager($data['cohort_id'], $data['instance_id']);
    $estado_ases_csv_manager->execute();
});
/* Aquí comienza la carga de historial academico*/
$api->post("$carga_historia_academica/:cohort_id/:instance_id", function($args) {
    $cond_excepcion_manager = new HistoriaAcademicaEIManager();
    $cond_excepcion_manager->execute();
});
$api->run();
```

Con el codigo anterior nos aseguramos que el API de carga masiva reciba los datos enviados desde el frontend, sin embargo quien los procesa, `HistoriaAcademicaEIManager` es el proximo tema a tratar.

- Manager de información externa (`ExternInfoManager`)

Una vez terminado el paso anterior, ya tenemos la interfaz para cargar el formulario, y ya se esta recibiendo la información (un formulario con un input tipo file) el cual debe procesarse, en este punto, es posible obtener este archivo de la variable global `$_FILES`, sin embargo esto es demaciado trabajo para realizar de forma manual, además de ser un codigo bastante reusable.
Para encargarnos de esto, tenemos a la clase `ExternInfoManager`, la cual provee, bajo la ejecución de el metodo `execute` la lectura de el archivo, la validación general de el tipo de archivo y otras validaciones relacionadas a la variable `$_FILES` y a como llega este por medio de la petición AJAX.
**Adicionalmente se validan los headers de el archivo recibido, esto se explicara en detalle más adelante**
Todo esto es abstracto y se obtiene al momento de crear la clase `HistoriaAcademicaEIManager`
```php
class HistoriaAcademicaEIManager extends ExternInfoManager
{
    public __construct() {
        parent::__construct(HistoriaAcademicaEI::get_class_name());
    }
}
```

> - Objetos de origen externo (ExternInfo)



> - Definiendo la clase de objetos que vamos a manejar

 