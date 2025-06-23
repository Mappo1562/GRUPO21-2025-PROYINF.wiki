al utilizar apache se consideraron las siguientes opciones para todos los thread group:
* Number of Threads: 100
* Ramp-up period: 30 segundos
* loop Count: 1

además al crear el sampler de http request, lo unico que cambiaba en los 3 tipos de prueba fue el path, los datos comunes fueron:
* protocol: http
* Server Name: 127.0.0.1
* Port Number: 8000
* http request: GET

y los path usados fueron 
* para ver listado de los boletines: /boletines/
* para ver el detalle del boletín (de id 15 en este caso): /boletines/15/
* para ver la pestaña de eliminar usuario: /delete_user/

los resultados en loadtests/ corresponden a ver el detalle del boletín 15, en este se ve que no pasa del orden de milisegundos por ende seta dentro de los resultados esperados (menos de 1 segundo), se cree que esto es porque no existen muchos boletines en la base de datos, por ende es muy fácil buscarlos.

---
También se intento eliminar la cuenta de algún usuario pero no supimos como hacer el get previo para obtener el csrf token que usa django
