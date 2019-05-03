Para probar localmente, crear funcionalidad `ases_graphic_reports` junto con las siguientes acciones asociadas:
- program_report_agr
- faculty_report_agr
- sex_report_agr
- age_report_agr
- cond_excepcion_report_agr

**Archivos Relevantes:**

- `ases_graphic_reports.mustache`
- `reports_graphics_processing.php`
- `ases_reports_lib.php`
- `ases_graphics_reports.js`

Las gráficas están siendo implementadas con [Chart.js](https://www.chartjs.org/). (Revisar documentación y ejemplos en la página web)

![image](https://user-images.githubusercontent.com/20570884/56922527-013a2980-6a8e-11e9-8bfc-3545f0aad3c8.png)

Una vez registrados los permisos pertinentes, la página donde se encuentran los reportes tiene la siguiente ruta: 
[https://campusvirtual.univalle.edu.co/moodle/blocks/ases/view/ases_graphic_reports.php?courseid=XXXX&instanceid=XXXX](https://campusvirtual.univalle.edu.co/moodle/blocks/ases/view/ases_graphic_reports.php?courseid=41688&instanceid=624185). <br />
El reporte cuenta con los filtros ASES, ICETEX y Programa Académico, además de cohorte. Los valores de dichos filtros deben ser tenidos en cuenta en cada POST request de reportes gráficos. (Revisar archivo `reports_graphics_processing.php` para mayor entendimiento).

**Aplicación de filtros en la consulta SQL a la BD:**

![image](https://user-images.githubusercontent.com/20570884/56922872-d3091980-6a8e-11e9-9ddb-f61ecd68aeff.png)

Como se aprecia en la captura, la variable **`sub_query`** es definida con la función **`subconsultaGraficReport`**, la cual recibe los valores de los filtros como parámetros. El resto de la query se debe crear dependiendo de lo que se necesite, pero esta subconsulta debe estar siempre presente.