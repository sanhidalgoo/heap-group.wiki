# Reglas generales

- Siempre usar getters y setters.
  - Se permite añadir comportamiento.
  - Así solo existe un único punto de acceso.
  - Atributos siempre _privados_.
- Coloque la información del autor del código de cada archivo en la parte de arriba de cada archivo (como un comentario).

# Reglas para modelos
- Siempre se debe definir setters y getters.
- Se debe poner siempre un comentario que indique los atributos de la clase con su tipo de dato y una breve descripción.
- Siempre heredar de la clase `Model`.
- El nombre del modelo siempre en singular.
- Agregar método estático de validación de campos que debe ser llamado antes de crear cada modelo.

# Reglas para controladores

- Nunca hacer `echo` desde los controladores.
- Siempre heredar de `Controller`.
- No realizar validaciones en el controlador. Se deben realizar las validaciones en el modelo.
  - Así siempre la validación se hace desde un mismo lugar.
  - Cuando se tienen distintos controladores que necesitan validar una misma clase, es mejor que las validaciones estén solo en el modelo ya que se evita código replicado.

# Reglas para vistas

- Los archivos deben tener extensión `.blade.php`.
- Nunca mezclar código PHP con código HTML.
- Usar todos los métodos disponibles en la vista. No recaer siempre en el controlador, a menos que afecte de manera significativa el performance.
- No cargar instancias de modelos dinámicamente (en runtime) cuando no es necesario:
  - En la vista se necesitan varias instancias de un modelo A, y también se necesitan sus instancias de otro modelo asocioado B.
  - Desde el controlador solo se cargan todas las instancias del modelo A pero no los de B.
  - Esto hace que la vista tenga que hacer transacciones con la BD para cargar las instancias de B asociadas a las instancias de B.
  - Esto se soluciona cargando las instances de B junto con las de A desde el controlador para enviarse a la vista.

# Reglas para migraciones

- Nombres de archivos de migraciones con fechas siempre correctas.
- Nombres de tablas en bases de datos siempre en plural (modelos siempre en singular).

# Reglas para Rutas

- Toda ruta debe estar asociada a un método de algún controlador.
- Siempre seguir el mismo formato de las primeras rutas. Mantener la uniformidad.