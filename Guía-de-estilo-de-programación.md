Laravel Pint es un corrector de estilo de código PHP para minimalistas opinionated. Pint está construido sobre PHP-CS-Fixer y hace que sea sencillo para asegurarse de que su estilo de código se mantiene limpio y consistente.

Para mas detalles ver la documentacion:
* [https://laravel.com/docs/10.x/pint](https://laravel.com/docs/10.x/pint)
* [https://github.com/laravel/pint](https://github.com/laravel/pint)

Para su ejecucion se debe tener instalado y configurado todo el proyecto con sus respectivas dependencias. 
Una vez teniendo todo lo anterior solo basta con ejecutar en la raiz del proyecto.

`./vendor/bin/pint`
Esto hara que Pint corrija los problemas de estilo de código invocando el binario pint. 

Pint mostrará una lista completa de todos los archivos que actualiza. Puede ver incluso más detalles sobre los cambios de Pint proporcionando la opción -v cuando invoque a Pint:
`./vendor/bin/pint -v`