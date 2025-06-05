### 1-. Flexibilidad del sistema para soportar múltiples plantillas personalizables.  
Este concern impacta en la calidad a modo de:
* Modificabilidad agregar nuevas plantillas sin alterar el programa base.
* Usabilidad los usuarios podran crear y modificar las plantillas sin conocimientos técnicos.
* Reusabilidad se podrán volver a utilizar las plantillas.  


En lo que a arquitectura respecta, se tendrá que implementar una funcionalidad, donde se pueda gestionar todo lo respectivo a las plantillas.
### 2-. Capacidad de controlar los accesos a partir de distintos roles.  
Este concern impacta en la calidad a modo de:
* Seguridad solo le dará acceso a las personas con el rol correspondiente.  
* Integridad solo las personas con una cuenta y con un rol podrán acceder a parte del software.
* Flexibilidad si se quiere agregar un rol distinto, no es necesario hacer un cambio muy grande.  
 

En lo que a arquitectura respecta, se tendrá que implementar una funcionalidad, donde se pueda gestionar todo lo respectivo a los roles y además crear cada vista que se tendrá dependiendo de el rol de la cuenta, también se tendrá que implementar un login para verificar que cierto usuario realmente tiene un rol
### 3-. Integración con fuentes de datos confiables.
Este concern impacta en la calidad a modo de:
* Confiabilidad ya que se trabajara con datos revisados y específicos.  
* Correcto, ayuda a que los boletines no tengan errores a causa de una mala fuente.
* Mantenibilidad si se quiere agregar otra fuente, el cambio no debe ser tan grande.  
 

En lo que a arquitectura respecta, se tendrá que implementar una manera de validar los datos, con cierta tolerancia a fallos e integridad de los datos

