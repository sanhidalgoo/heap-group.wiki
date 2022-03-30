# Estilo del código

En el proyecto para verificar y formatear el estilo del código se usa [PHP_CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer).

PHP_CodeSniffer es un conjunto de dos scripts PHP; el script phpcs principal que tokeniza archivos PHP, JavaScript y CSS para detectar violaciones de un estándar de codificación definido, y un segundo script phpcbf para corregir automáticamente las violaciones del estándar de codificación. PHP_CodeSniffer es una herramienta de desarrollo esencial que garantiza que su código permanezca limpio y consistente. [Php_CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer)

# Uso del formatter para el proyecto

* Se añadieron 2 comandos para usar el formatter desde composer. Estos comandos deben ser ejecutados antes de hacer `commit` y `push`
  * `composer lint`: Imprime en pantalla los cambios necesarios para cumplir con la guía de estilo.
  * `composer format`: Hace los cambios necesarios en el código para cumplir con la guía de estilo.