| Campo| Información|
| -----| ---- |
| Autor | Juan Ramirez  |
| Nombre | Buscar codigo para encontrar a un estudiante |
| Descripción | Ingresar un codigo de 6 digitos, validar si es un codigo valido y encontrar el estudiante  |
| Datos entrada|  Código del estudiante.  |
| Datos salida| Nombre del estudiante, y codigo |
| Actor |Docente |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![](https://user-images.githubusercontent.com/101824429/169162142-8050743b-4e78-45dc-aa79-6a8cf4589b64.PNG)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Buscar"| El sistema busca el codigo del estudiante |
| 3. Validar que el codigo sea un codigo valido  |Si el codigo es valido mostrar el estudiante y su materia|
|5. General el código y el nombre del estudiante | |

## Excepciones
| Actor | Sistema|
| -----| ---- |
| 1. Codigo no valido y/o incompleto |  Se muestra un mensaje que diga que el codigo no es valido|
| 2. Campo vacio |  Se muestra un mensaje que diga que el campo esta vacio|

