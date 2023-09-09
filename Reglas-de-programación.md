## Reglas Generales
* Las variables constantes que se usan dentro de la aplicacion deben estar configuradas en `\config\constants.php`, con el proposito de poder escalar la aplicacion sin tener valores quemados. `CONSTANTS ES DISTINTO A LAS VARIABLES DE ENTORNO DE LA APLICACION`.
* **Evitar comentarios**: En la medida de lo posible evita comentar mucho el codigo, el codigo de por si se debe entender con tan solo leer el codigo, en caso de que sea necesario agregar algun comentario asegurate de cumplir con lo siguiente:
    * Comentarios Significativos: Asegúrate de que el código esté documentado adecuadamente con comentarios significativos. Describe la funcionalidad, propósito y cualquier información importante sobre las variables y métodos.

## Reglas Controladores
* Evitar dejar `echo` o logs en los controladores a no ser que sean informativos. Evitar dejar logs de debugging
* 
## Reglas Vista
* Toda vista debe extender del layout app
* Todas las vistas deben ser Blade. 
* No se puede incluir codigo `php` dentro de una vista, en su efecto usar las cualidades de blade
* 
## Reglas Rutas
* Toda ruta debe estar asociada a un controlador. 

