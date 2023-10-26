## Reglas del repositorio
### Reglas generales

* El manejo de tareas se hará desde GitHub Projects.

* Toda issue debe estar relacionada con una rama.

### Reglas de las ramas

* La estructura que se usará será la siguiente: `[tipo]/[descripción]` ej. `feature/busqueda-productos`.

* Los tipos que se usarán serán los siguientes:

  * **feature:** Las ramas con el prefijo "feature/" se utilizan para desarrollar nuevas funcionalidades o características en el proyecto. Ejemplo `feature/agregar-comentarios`.

  * **fix:** Las ramas con el prefijo "bug/" se utilizan para corregir errores o problemas en el código existente. Ejemplo `fix/corregir-autenticacion`.

### Reglas de los commits

* La estructura que se usará será la siguiente: `[Verbo] [descripción]` ej. `Implementar busqueda de productos`.

* Los verbos que se usarán serán los siguientes:

  * **Implementar:** se utiliza cuando se está agregando una nueva funcionalidad o característica que no existía previamente en el proyecto. Ejemplo `Implementar búsqueda de productos`.

  * **Corregir:** se utiliza cuando se está solucionando un error o un fallo en el código existente. Esto puede incluir solucionar bugs, arreglar comportamientos inesperados o hacer ajustes para que el código funcione correctamente. Ejemplo `Corregir error de validacion en formulario de registro`.

  * **Eliminar:** se utiliza cuando se está eliminando código, archivos o funcionalidades de tu proyecto. Esto puede ser necesario si estás limpiando código obsoleto, deshaciéndote de características que ya no son necesarias, o realizando una refactorización importante. Ejemplo `Eliminar funcion de autenticacion obsoleta`.

  * **Actualizar:** se utiliza cuando se está realizando cambios que no entran directamente en las categorías de corregir, implementar o eliminar, pero aún así están modificando el código existente de alguna manera. Pueden ser actualizaciones de dependencias, mejoras de rendimiento, cambios de diseño, entre otros. Ejemplo `Actualizar bibliotecas de terceros para solucionar vulnerabilidades`

* No se pueden usar signos de puntuación, como lo son las tildes (´), puntos (.) o comas (,).