Luego de revisar el Software con SonarQube, se hicieron los siguientes cambios en el código:
### settings.py:
 - ocultar key con un .env
### app/views.py:
 - eliminar variables que no se usan
 - quitar mayúsculas de inicio en nombres de funciones
### proyectogrupo8/views.html:
 - eliminar comentarios
### forms.py:
 - eliminar comentarios
### index.html:
 - agregar lang="es" en la etiqueta html (por error se realizo en la etiqueta head, por eso queda un error de Reliability)
### Register.html:
 - agregar lang="es" en la etiqueta html
 - agregar titulo en el head
### login.html:
 - agregar lang="es" en la etiqueta html
 - agregar titulo en el head

Los errores que quedan en Maintainability son porque el parámetro request no esta utilizado, pero como se esta trabajando con django es imposible quitar ese parámetro. 
Por otro lado hay varios Security hotspots que quedaron, los cuales son para verificar si los tipos de solicitudes son seguras o no, es decir, necesitaremos asegurar que si una vista utiliza GET, utilice este y no un POST por ejemplo, esto se puede hacer agregando @require_GET arriba de la función de la vista. 
En las imágenes no se adjuntan todos los errores, no se consideran los que son idénticos en distintas partes del programa.