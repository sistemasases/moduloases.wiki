# Lineamientos Módulo ASES
Es un plugin de moodle de tipo bloque, que está diseñado para sistematizar el proceso de seguimiento estudiantil que se realiza dentro de la estrategia ASES. Es una aplicación web que sirve para gestionar la información de la estrategia ASES. El Módulo ASES permite:
* Gestión de usuarios pertenecientes a la estrategia, cada uno con sus respectivos roles.
* Registrar en detalle todo el proceso socioeducativo que se le hace a los beneficiarios del programa.
* Realizar reportes con el fin de mostrar información relevante respecto a los seguimientos socioeducativos.

El proyecto se divide en las siguientes carpetas:
* classes
* managers
* amd
* view
* style
* templates
* Core

## Managers
- Para los archivos *lib*:
  * El prefijo para los archivos debe ser: pref_*
  * Las funciones internas deben iniciar con guión bajo ( _ )

- Para los archivos *api*:
  * No debe tener consultas en la base de datos (no hace uso de la base de datos)
  * No define funciones
  * No más de tres (3) líneas
  * El api sólo puede llamar a su lib (no puede llamar a otro lib)
  * Comentar la función, incluir parámetros y validaciones

## Amd


## Core
* En esta carpeta se incluyen archivos por consenso general (Security, Core_DB, Formularios, Periodo)
* Las funciones deben utilizar sólo los parámetros que ingresen
* No modifica estados (variables)
* El prefijo para los archivos debe ser: core_*

Cada módulo se divide en un archivo de interfaz y diversas carpetas de versiones con la implementación:
- interfaz.php
- Carpeta de versión v1:
  - implementación.php
- Carpeta de versión v2:
  - implementación.php

# Glosario
* ASES:
* 

# Pruebas
