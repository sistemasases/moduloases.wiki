La siguiente es una lista de caracteristicas consideradas "buenas practicas", en casos excepcionales pueden ser rotos.
- Una vista en ningun momento deberia superar las 200 lineas.
- Un archivo js (amd) no deberia tener más de 7 lineas seguidas estructuradas, opte mejor por establecer funciones que agrupen acciones relacionadas de manera individual.
- Un metodo en js no deberia tener más de 50 lineas.
- Un componente mustache reusable (que otras templates lo pueden incluir, o que en otras views además de su view homonima lo usen) debe tener la documentación pertinente a el contexto y un ejemplo mostrando este como deberia ir. [Aquí puede encontrar un ejemplo.](https://github.com/moodle/moodle/blob/master/user/templates/status_field.mustache).
-  No debera usarse la generación de php en codigo html (ej: ```php  $html.='<div class="username">'.username.'</div>'; ``` ni mucho menos en js, alternativamente utilize los templates mustache, es posible usarlos tanto desde php como desde js.
- Si una función de una lib tentativamente tiene un uso general (usada en más de un archivo php en distintos manager o libs) esta debera estar contenida en una libreria de uso general.
- Bajo ninguna circunstancia deben reescribirse clases css genericas (ej: `.button .div .btn-success, .modal, .p` ), en su lugar deberá usar preferiblemente clases adicionales, o en su defecto en  selectores relativos a la view (ej: `'.mi-view .button', '.mi-view .div',  '.mi-view .btn-success', '.mi-view .modal', '.mi-view .midiv .p'` ).
- No debera usarse la función `css` de jquery para modificar los estilos, en su lugar deberá usarse las funciónes `removeClass` o `addClass`, esto con el fin de hacer los estilos de el sistema trazables.
- El metodo `template.render` en amd podrá renderizar a lo más una plantilla en todo el codigo de el modulo, con el fin de no volver compleja la presentación de datos, en su lugar haga "herencia" de plantillas (como funcióna el bloque de menú).

