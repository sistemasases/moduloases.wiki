# Carga masiva centralizada
## Conocimientos previos necesarios
- Ases API
- Validable
- Ases DAO
- Herencia PHP
> Pede visitar el siguiente [enlace](http://php.net/manual/es/language.oop5.inheritance.php)
- Traits PHP 
> Puede visitar el siguiente [enlace](http://php.net/manual/es/language.oop5.traits.php)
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

En el codigo anterior podra notar que el constructor es algo extraño, esta haciendo uso de una clase llamada `HistoriaAcademicaEI` y esta usando un metodo estatico para el metodo `get_class_name()`.
Todo esto puede resultar sumamente extraño, por lo que podra preguntarse que esta sucediendo aquí :cry: , pero no se preocupe, no es tan terrible como parece.
`HistoriaAcademicaEI` cumple el importante rol de describir cada fila de el archivo CSV, en otras palabras es el que permite la ya mencionada validación de los headers de el archivo CSV que se va a subir, `ExternInfoManager` se encarga de comparar las propiedades <b>publicas</b> de la clase `HistoriaAcademicaEI` y los headers de el archivo CSV.
En caso de que resulte ser que los headers y las propiedades publicas de la clase, un error sera retornado, no se preocupe, todo será manejado por defecto por usted (incluso, y sobre todo en la vista de carga de el archivo), aunque puede sobrecargar algunos metodos de `ExternInfoManager` si desea algún comportamiento diferente.

**Los atributos privados y protegidos de la clase no intervienen en la validación de el archivo CSV, por lo que puede añadirlos o quitarlos de la clase `HistoriaAcademicaEI` y esto no implicara nada en la validación de el archivo CSV subido**

Por ejemplo, teniendo la clase `HistoriaAcademicaEI` como la siguiente:

```php
class HistoriaAcademicaEI {
public $periodo;
/**
* @see usuario.id
*/
public $id_usuario_ases;
public $nota;
}
```
el csv ingresado debera ser de la siguiente manera: <br>

| periodo | nota | id_usuario_ases |
|---------|------|-----------------|

de otra forma, sera retornado un error indicando que headers faltan, y cuales sobran, por supuesto la base de datos no se tocara :face_with_head_bandage:.
Sin embargo, podria ser problematico pasar a hacer cualquier movida en la base de datos sin antes revisar cualquier cosa que posiblemente pueda causar un error fatal, para esto, puede usar distintas formas de validación, una de ellas es la validación basica de las propiedades, es decir chequear que las propiedades sean numericas, con cierta longitud si son strings, propiedades requeridas, etc.
La idea en sentido general es que `HistoriaAcademicaEI` sea un objeto validable, para eso existe la clase `Validable`
```php
class HistoriaAcademicaEI extends Validable {
public $periodo;
/**
* @see usuario.id
*/
public $id_usuario_ases;
public $nota;
}
```
Para todos aquellos errores basicos de campos que ya se mencionaron existe el trait `validate_object_fields`, así nuestra clase `HistoriaAcademicaEI` quedará
```php
class HistoriaAcademicaEI extends Validable {
 use validate_object_fields;
public $periodo;
/**
* @see usuario.id
*/
public $id_usuario_ases;
public $nota;
}
```
Para las validaciones básicas de propiedades aún nos hace falta un paso importante, mencionar que hace válidos nuestros campos `$nota, $periodo y $id_usuario_ases`, para eso existe el metodo `define_field_validators()` el cual esta echo para hacer exactamente eso.
```php
class HistoriaAcademicaEI extends Validable {
    use validate_object_fields;
    public $periodo;
    /**
     * @see usuario.id
     */
    public $id_usuario_ases;
    public $nota;
    public function define_field_validators(): stdClass
    {
        /** @var  $field_validators HistoriaAcademicaEI */
        $field_validators = new stdClass();
        $field_validators->id_usuario_ases = [FieldValidators::required(), FieldValidators::numeric()];
        $field_validators->nota = [
            FieldValidators::required(), 
            FieldValidators::numeric(),
            FieldValidators::between(0,5)];
        return $field_validators;
    }
}
```
Con esto, se estará haciendo una validación básica de las filas de el archivo CSV, al igual que antes, el sistema se encargará por usted de detectar los errores y mostrarlos en la interfaz gráfica y por supuesto *la base de datos no será tocada*, trate de pensar en el modelo **declarativo**, usted solo defina como debe ser, internamente se validara y mostrara si algo no concuerda con lo que usted ha dicho.
No es requerido usar el trait  `validate_object_fields`, sientase libre de validar las cosas en el metodo `valid` de 
`HistoriaAcademicaEI` (heredado de la clase `Validable`), siempre y cuando use el metodo `add_error` de forma correcta, tendrá el mismo efecto que lo logrado con el trait `validate_object_fields` y el metodo `define_field_validators`.

Por supuesto, las validaciones siempre van más allá de simples validaciones de campos, probablemente desee verificar la existencia o no existencia de ciertos valores en la base de datos, para eso puede sobrecargar el metodo `valid` definido de `HistoriaAcademicaEI`.

`id_usuario_ases` hace referencia la tabla talentospilos_usuario.id, por lo que no es descabellado pensar que querriamos verificar que este usuario con dicho id ya existiera, por tanto, haciendo uso de un los DAO, el codigo quedaria así:

```php
class HistoriaAcademicaEI extends Validable {
    use validate_object_fields;
    public $periodo;
    /**
     * @see usuario.id
     */
    public $id_usuario_ases;
    public $nota;
    public function define_field_validators(): stdClass
    {
        /** @var  $field_validators HistoriaAcademicaEI */
        $field_validators = new stdClass();
        $field_validators->id_usuario_ases = [FieldValidators::required(), FieldValidators::numeric()];
        $field_validators->nota = [
            FieldValidators::required(),
            FieldValidators::numeric(),
            FieldValidators::between(0,5)];
        return $field_validators;
    }
    public function valid(): bool
    {
        $parent_valid = parent::valid(); // TODO: Change the autogenerated stub
        $user_exists = AsesUser::exists(array(AsesUser::ID => $this->id_usuario_ases));
        if(!$user_exists) {
            $this->add_error("El usuario con id $this->id_usuario_ases no existe en la tabla talentospilos_usuario", 'id_usuario_ases');
        }
        return $parent_valid && $user_exists;
        
    }
}
```
Con solo esto, se habrá validado si el campo `id_usuario_ases` tenia sentido o no, pero hay algo que aun es de prestar atención, la linea donde se llama `add_error`.
```
 $this->add_error("El usuario con id $this->id_usuario_ases no existe en la tabla talentospilos_usuario", 'id_usuario_ases');
```
El primer argumento es por supuesto, lógico, un mensaje de error que mostrar, pero el segundo argumento es un poco confuso.
El segundo argumento de la función `add_error` tiene el nombre `$fieldname`, se usa en todos aquellos errores que tengan relación directa con una propiedad de la clase, como es de echo el caso, este error esta directamente relacionada con la propiedad `id_usuario_ases`. Por supuesto habrán otros errores que no tienen relación directa con una propiedad de clase, razón por la cual este argumento de `add_error` no es requerido.
Este argumento se usa principalmente al momento de mostrar los datos en el dataTable, si es correctamente usado, el campo será **resaltado** y el mensaje de error aparecerá por sobre la celda en el dataTable.
Si no ingresa el argumento `$fieldname`, de todas formas el error aparecerá en la tabla de resumen de mensajes, seguramente en la columna de Errores.

Si tiene muchos errores que validar, o la validación es especialmente compleja, o construir el mensaje de error necesita de más de una linea de codigo, puede preferir mover la validación a un metodo privado para mantener la función `valid`, y su salud :face_with_thermometer: de forma controlada.

```php
class HistoriaAcademicaEI extends Validable {
    use validate_object_fields;
    public $periodo;
    /**
     * @see usuario.id
     */
    public $id_usuario_ases;
    public $nota;
    public function define_field_validators(): stdClass
    {
        /** @var  $field_validators HistoriaAcademicaEI */
        $field_validators = new stdClass();
        $field_validators->id_usuario_ases = [FieldValidators::required(), FieldValidators::numeric()];
        $field_validators->nota = [
            FieldValidators::required(),
            FieldValidators::numeric(),
            FieldValidators::between(0,5)];
        return $field_validators;
    }
    private function validar_id_usuario_ases() {
        $user_exists = AsesUser::exists(array(AsesUser::ID => $this->id_usuario_ases));
        if(!$user_exists) {
            $this->add_error("El usuario con id $this->id_usuario_ases no existe en la tabla talentospilos_usuario", 'id_usuario_ases');
            return false;
        } else {
            return true;
        }

    }
    public function valid(): bool
    {
        $parent_valid = parent::valid(); 
        $usuario_ases_valido = $this->validar_id_usuario_ases();
        return $parent_valid && $usuario_ases_valido;

    }
}
```
**Ahora bien, `  $parent_valid = parent::valid(); ` siempre debe ser ejecutado al inicio de el metodo, tal y como dicen las buenas practicas de la herencia y la sobrecarga de metodos.***

Volviendo al tema de `HistoriaAcademicaEIManager` aún hay algo por hacer, y eso será establecer la forma en que se guardarán los datos.


 