* **Actualizar programa:** UPDATE sobre talentospilos_user_extended. <br>
* **Asociar código a usuario ases:** INSERT sobre talentospilos_user_extended. <br>
* **Eliminar usuario ases repetido con diferente código:** DELETE sobre talentospilos_usuario. <br>
* **Eliminar usuario ases repetido con igual código:** UPDATE sobre talentospilos_user_extended y establecer tracking_status en 0 para los programas inactivos. <br>
* **Cambio de código de un estudiante:** Se busca en la tabla user de moodle el estudiante con el código correcto y se actualiza en user_extended sin borrar el registro en user. <br>
* **Período actualizado:** Se deben actualizar las fechas del período en curso para que funcionen permisos. <br>