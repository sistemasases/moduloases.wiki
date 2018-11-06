### Todo lo aquí explicado es una vista general de lo que los objetos extendiendo de BaseDAO pueden hacer, por tanto, para utilizarla en todo su potencial es altamente recomendado que se le de un vistazo a el código fuente, o bien se haga uso de un buen IDE para PHP el cual autocomplete metodos y funciones disponibles en el código y que muestre de buena forma los comentarios PHP en formato MD, BaseDAO esta lo suficientemente comentada para su uso con solamente leer la documentación de los metodos, pero sin un buen IDE no es posible sacarle provecho a dicha documentación.

## Estado actual

Moodle ofrece una manera sencilla y rápida para acceder a la base de datos, sin embargo el echo de que sea un acceso sencillo y rápido es solo cierto si el acceso a la base de datos se utilizara en contadas veces, y no se necesitara un tratamiento de los datos obtenidos de la BD demasiado elaborado, ni una validación exhaustiva de dichos datos.

## Problemática
Si se obtienen en un momento dado todos los registros de la tabla talentospilos_usuario usando los métodos ofrecidos por moodle, no existe forma de inferir que atributos dicho objeto tendrá, lo que implica un conocimiento por parte de el desarrollador muy amplio de que columnas tiene cada tabla de la base de datos, o bien una permanente consulta de el esquema de la base de datos para ver que columnas tiene una tabla particular .

Si se tiene en un momento dado un objeto que se quiere almacenar en la tabla talentospilos_usuario, usando los métodos ofrecidos por moodle, esto es sencillo y rápido siempre y cuando el objeto sea completamente válido para ser almacenado, si hay algo que va mal, los metodos por defecto indicaran que existe un problema con la base de datos y hará falta un proceso de debugeo que implica mirar logs de el sistema o activar el modo desarrollador, lo cual no es presisamente util si se quieren subir datos de forma masiva (usando csv por ejemplo) o si se quiere hacer un API para crear registros en la base de datos.
Actualmente, la mayoría de sistemas ofrecen soluciones a estos problemas comunes, haciendo uso de ORM o de DAO, siendo esta ultima forma menos utilizada por los sistemas que estan construidos sobre framework y mucho más usada por los sistemas construidos  sin utilizar frameworks.

## Solución 
Por la naturaleza de el plugin ASES y moodle se hace a un lado la solución de usar un ORM elaborado, ya que aumentaría la lógica y dependencia de el proyecto a un sistema muy grande y complejo (como lo es ORM), razón por la cual se ha optado por una solución más liviana y menos dependiente de terceros.

La opción más viable ha sido construir un híbrido entre los conceptos de DAO y la sintaxis de django ORM, con esto en mente, el resultado fue una unificación de la descripción de el objeto que mapea cada tabla de la base de datos en una clase, clase la cual tendrá sus propios métodos que permiten un ejercicio de el CRUD completo.

### Un vistazo rapido de que es la clase BaseDAO
La base de la que todo parte es la clase [BaseDAO](https://github.com/sistemasases/moduloases/blob/master/classes/DAO/BaseDAO.php), el cual tiene los métodos básicos de CRUD además de métodos auxiliares que indican el nombre de tabla, campos numéricos, campos requeridos, campos requeridos con valor por defecto en la base de datos, etc.

Contiene también los metodos necesarios para hacer validaciones basicas sobre un objeto, con su propio formato de errores.

## Crear instancias de BaseDAO para una tabla especifica.
Suponga que desea crear una clase que pueda acceder a la tabla `talentospilos_municipio` por medio de la clase BaseDAO, en este caso debera crear una clase con el nombre que prefiera y hacer que extienda de BaseDAO, además de hacer que cada propiedad publica de esta corresponda a una columna en la base de datos de la tabla `talentospilos_municipio`.

* Note que se ha dicho que cada propiedad publica debe corresponder con una columna en la base de datos, no pasa lo mismo con las propiedades privadas, estas pueden ser cualquier cantidad y tener cualquier nombre.

Para este punto tendriamos algo como lo siguiente:
```php
<?php
require_once('BaseDAO.php');
class Municipio extends BaseDAO  {
    public $id;
    public $codigodivipola;
    private $custom_property1;
    private $this_not_should_have_a_column_name;
    public $cod_depto;
    public $nombre;

   function get_numeric_fields(): array {
        return array('cod_depto', 'codigodivipola'); 
   }
...
```
Cabe resaltar que la función `get_numeric_fields()` es opcional, sin embargo si se desea tener una validación correcta de los valores numéricos, es indispensable implementar dicha función, así cuando se desee guardar el objeto este impedirá que se ejecute algo en la base de datos si los campos numéricos son incorrectos.

Aunque hace falta algo, el nombre de la tabla que se esta mapeando, esto se hace por medio de el metodo `get_table_name` la cual es una función que se debe implementar obligatoria mente (la única función obligatoria de BaseDAO), el cual se llamara al momento de ejecutar métodos referentes al CRUD.
```php
 <?php
require_once('BaseDAO.php');
class Municipio extends BaseDAO  {
    public $id;
    public $codigodivipola;
    public $cod_depto;
    public $nombre;

    public static function get_table_name(): string {
        return 'talentospilos_municipio';
    }
...
```
Con esto listo, es posible acceder a cualquier método que se base en consultas sobre municipios, al igual que es posible crear municipios por medio de la función `save`.

Un municipio puede ser creado de cualquier array o objeto con almenos una propiedad compartida entre el y la clase `Municipio` por medio de el constructor o por medio de el metodo `make_from($object_or_array)`, sin embargo si el objeto o array no tiene ninguna propiedad compartida con la clase `Municipio`, se activara un `throw` de tipo `ErrorException` con el mensaje indicando el error.

Adicionalmente, si el objeto o array del que se desea construir el `Municipio` tiene almenos una propiedad compartida con `Municipio` y otras propiedades que no corresponden a columnas de la tabla `Municipio`, el municipio sera creado, y solo aquellas propiedades que sean compartidas con el objeto o array serán asignadas.

* Caso de prueba:
```php
<?php
$std_municipio = new stdClass();
$std_municipio->nombre = 'CALI';
$array_municipio = new array('nombre' => 'CALI');
$municipio_from_array = new Municipio();
$municipio_from_array->make_from($array_municipio);
$municipio_from_object = new Municipio($std_municipio);
$this->assertEqual($municipio_from_object , $municipio_from_array); // true

$person = array ('age'=>54, 'nombre' => 'CALI', 'lastname'=>'Cordoba');
$municipio_from_any = new Municipio($person);
$this->assertEqual($municipio_from_object , $municipio_from_any); // true
```

## Métodos de lectura (consultas select):
Todos los metodos de consulta son estaticos, es decir, se acceden por medio de por ejemplo `Municipio::get_all()`, e igualmente cada metodo de consulta obtiene instancias de tipo `Municipio`.
- ```get_all```: Obtiene todos los objetos de la base de datos.
- ```get_by(array $conditions, ...)```: Obtiene los objetos de la base de datos que cumplen con las condiciones dadas en el array clave-valor $conditions, cada llave de dicho array es un campo de columna, mientras que los valores son condiciones de igualdad a cumplir, así, si se desea obtener el municipio con nombre 'CALI' se debe ejecutar el metodo
```php
$municipios = Municipio::get_by(array('nombre'=>'CALI');
```
- ```_get_options($fields, ...) ```: Obtiene un array clave valor, la clave y el valor son columnas de la tabla llamada y estan especificados en la variable `fields`.
##### _get_options es altamente utilizado para llenar selects en formularios HTML.
Suponga que queremos tener un array clave valor de municipio, donde la clave sea el id de el municipio y el valor sea el nombre de el municipio, con el fin de rellenar un select de un formulario de municipios, para esto
debemos ejecutar el siguiente codigo:
```php
$options = Municipio::_get_options('id,nombre');
```
Con lo cual, podemos tener un caso de pruebas similar al siguiente:
```php
$options = Municipio::_get_options('id,nombre', 'nombre');
$options_slice = array_slice($options, 0, 3);
$this->assertEqual($options_slice, array(14=>'ABEJORRAL', 832=>'ABREGO', 15=>'ABRIAQUÍ'));
```
De el anterior ejemplo, podemos ver que hemos usado un segundo argumento para llamar a `_get_options`, este indica por que columna debe ir ordenada la consulta, esta columna debe ser una de las dos indicadas en `$fields`. Para la referencia completa de `_get_options`, visite [BaseDAO](https://github.com/sistemasases/moduloases/blob/master/classes/DAO/BaseDAO.php).

## Metodos de guardado (insert or update)
- `save()`: Dada una instancia de un `Municipio`, se puede llamar en cualquier momento el metodo `save()`, el cual funciona como un insert or update, si la instancia de `Municipio` tiene un atributo llamado `id` y este tiene un valor, se actualizara este registro en la base de datos donde el `id`corresponda, haciendo las veces de `update`, si no tiene, se ejecutara un `insert` y el `id` de el nuevo objeto sera asignado a la instancia de `Municipio`.

Lo anterior solo sucedera si el objeto es valido, el metodo `save()` siempre ejecutara el metodo `valid()`, si la instancia no es válida, entonces se retornara `false` y no se enviara ningún dato a la base de datos, adicionalmente los errores se podran extraer usando el metodo `get_errors()`. Para ampliar la información valla a la sección de **Validación**.
```php
<?php
$municipio = new Municipio(array('codigodivipola' => 1 , 'cod_depto' => 1, 'nombre'=> 'CALI'));
$municipio.save(); // true es retornado, el registro es creado en la base de datos y $municipio->id es inicializado
$municipio_invalido = new Municipio(array('codigodivipola' => 'im_not_a_number' , 'cod_depto' => 1, 'nombre'=> 'CALI'));
$municipio_invalido.save() // false es retornado, no se envia nada a la base de datos y `get_errors()` indicara exactamente que no es correcto. Vea `BaseDAO->_errors` y `BaseDAO->_errors_object` para mas información
$cali = Municipio.get_by(array('nombre'=>'CALI'));
$cali->codigodivipola = 9;
$cali->save(); // true es retornado, el registro es actualizado en la base de datos
```

