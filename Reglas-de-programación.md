## Reglas Generales
* **Constants:** Las variables constantes que se usan dentro de la aplicacion deben estar configuradas en `\config\constants.php`, con el proposito de poder escalar la aplicacion sin tener valores quemados. `CONSTANTS ES DISTINTO A LAS VARIABLES DE ENTORNO DE LA APLICACION`.
* **Evitar comentarios**: En la medida de lo posible evita comentar mucho el codigo, el codigo de por si se debe entender con tan solo leer el codigo, en caso de que sea necesario agregar algun comentario asegurate de cumplir con lo siguiente:
    * **Comentarios Significativos:** Asegúrate de que el código esté documentado adecuadamente con comentarios significativos. Describe la funcionalidad, propósito y cualquier información importante sobre las variables y métodos.
* **Nomenclatura de Variables y Métodos:** 
    * **camelCase:** Los nombres de metodos y atributos usaran este estandar.
    * **Screaming Snake Case:** Se usara para las variables y atributos constantes
    * **Pascal Case:**  Se usara para el nombre de las clases.
    * **Snake Case:** Para los campos de la base de datos y los nombres de las tablas.
* **Evitar Código Duplicado:** Evita la duplicación de código siempre que sea posible. Si encuentras código repetido, considéralo una señal de que podría necesitar refactorización.
* **Boy Scouting Principle:** Deja el codigo en el que estas trabajando mejor de lo que te lo encontraste.


## Reglas Controladores
* Evitar dejar `echo` o logs en los controladores a no ser que sean informativos. Evitar dejar logs de debugging
* **Principio de Responsabilidad Única (SRP):** Aplica el principio SRP, lo que significa que cada controlador debe tener una única responsabilidad. Evita que los controladores se vuelvan demasiado grandes y difíciles de mantener.
* **Evitar Lógica de Negocio Compleja:** Evita incluir lógica de negocio compleja en los controladores. Considera mover la lógica a clases de servicio dedicadas.
* **Validación de Datos:** No dejar la validacion de datos dentro de los controladores. En su efecto mueve las validaciones al modelo o realiza la validación de datos en los formularios y solicitudes antes de procesarlos en el controlador. Puedes utilizar solicitudes de validación de Laravel para esto.
*  **Minimiza la cantidad de consultas a la base de datos:** Evita realizar múltiples consultas a la base de datos en un solo método del controlador. En su lugar, utiliza las relaciones definidas en los modelos Eloquent para cargar datos relacionados de manera eficiente.
* **Filtros de autorización y autenticación:** Utiliza los filtros de autorización y autenticación de Laravel para proteger las rutas o métodos que requieran autenticación o autorización. Esto separa claramente la lógica de seguridad del controlador.
* **Manejo de rutas:** Evita definir rutas directamente en el controlador. Las rutas deben estar definidas en archivos de rutas o en clases de controladores específicas para rutas.

## Reglas Vista
* No repetir codigo en las vistas, procurar usar plantillas.
* Todas las vistas deben ser Blade. 
* **Separación de la Lógica:** Mantén la lógica de presentación (HTML, Blade) separada de la lógica de aplicación en tus vistas. Evita la lógica de PHP en las vistas siempre que sea posible.
* **Utilizar Directivas Blade:** Aprovecha las directivas Blade de Laravel para simplificar la presentación de datos en las vistas. Esto incluye @if, @foreach, @include, etc.
* **Componentes Blade:** Utiliza componentes Blade para reutilizar bloques de código HTML y mantener vistas limpias y legibles.

## Reglas Rutas
* Toda ruta debe estar asociada a un controlador. 
* **Nombres de Rutas Descriptivos:** Da nombres descriptivos a tus rutas. Esto mejora la legibilidad y facilita el mantenimiento.
* **Grupos de Rutas:** Agrupa rutas relacionadas en grupos utilizando el método Route::group(). Esto permite aplicar middleware y otros atributos de manera eficiente.
* **Rutas con Parámetros:** Utiliza rutas con parámetros para capturar datos dinámicos en la URL, en lugar de crear rutas separadas para cada elemento.
* **Middleware Específico por Ruta:** Asigna middleware específico a rutas que lo requieran, en lugar de aplicar el mismo middleware a todas las rutas.

## Reglas modelos
*  **Comentarios de encabezado:** Cada modelo debe tener un comentario de encabezado con los atributos relacionados al modelo. Enumera los atributos del modelo y describa brevemente su proposito.
*  **Métodos de acceso:** Cada atributo del modelo debe tener métodos de acceso (**getters**) y, si es necesario, métodos de establecimiento (**setters**).
*  **Relaciones:** Si el modelo tiene relaciones con otros modelos, debes definir métodos que describan esas relaciones. Sigue el formato de Laravel para definir relaciones, y proporciona comentarios descriptivos:

  ```php

public function relacion(): BelongsTo
{
    return $this->belongsTo(OtroModelo::class);
}

public function getRelacion(): OtroModelo
{
    return $this->relacion;
}

public function setRelacion(OtroModelo $otroModelo): void
{
    $this->relacion = $otroModelo;
}
  ```
*  **Atributos protegidos:** Define los atributos que son asignables masivamente en el modelo utilizando la propiedad $fillable en el modelo. Esto es importante para la seguridad y la funcionalidad de Eloquent.

## Reglas migraciones

* **Estructura de clase coherente:** Sigue una estructura coherente para las clases de migración. Por lo general, Laravel utiliza la clase anónima return new class extends Migration. Mantén este formato y asegúrate de que las funciones up y down estén claramente definidas.
*  **Uso de tipos de columnas adecuados:** Utiliza los tipos de columna apropiados para los datos que se almacenarán en la base de datos. Por ejemplo, utiliza string para campos de texto, integer para enteros, double para números decimales, y así sucesivamente.
*  **Claves foráneas coherentes:** Define las claves foráneas de manera coherente utilizando foreignId('columna_id')->references('id')->on('tabla'). Esto asegura que las relaciones de base de datos se establezcan correctamente.
* **Evita SQL crudo:** Evita el uso de SQL crudo en las migraciones. En su lugar, utiliza las funciones proporcionadas por Laravel para definir la estructura de la base de datos.
