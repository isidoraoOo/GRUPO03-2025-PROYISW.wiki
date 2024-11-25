por agregar:
- Los aspectos que lograron ser trabajados (los cuales deben ser coherentes con las HU
documentadas).
- Identificar las principales funcionalidades y la o las historias de usuario con las que se
asocian (matriz de trazabilidad).
- Deberán incluir un enlace a un video (de no más de 5 minutos) en el README (el video
debe poder ser accesible, en caso contrario se considerará como no realizado)
donde como grupo muestren el resultado final del sistema implementado (o lo que
lograron implementar).

------------------------------------------------------------------------------------------------------------------------------

El objetivo principal de nuestro proyecto se fundamenta en la optimización de la búsqueda y selección de fuentes en el proceso de creación de boletines. A lo largo del desarrollo de la aplicación, se documentaron diversas historias de usuario que describían funcionalidades que, a nuestro criterio, aportaban algún tipo de valor para el cumplimiento de dicho propósito:
> * Ingreso de fuentes a la plataforma
> * Generación de resúmenes de las fuentes
> * Selección de fuentes en base a parámetros específicados
> * Asignación de roles y permisos
> * Archivo de solicitudes pasadas
> * Blog de noticias actuales
Lamentablemente, no logramos alcanzar a implementar todas ellas de manera idónea en el resultado final. 

 <br>
Algunos aspectos que lograron ser trabajados corresponden a la conexión de la plataforma con una base de datos, de forma tal que la aplicación permite ingresar registros, generar automáticamente resúmenes para las fuentes ingresadas, y recuperar y mostrar una selección de tuplas filtradas en función de las categorías indicadas en un buscador. Así mismo, fue posible implementar la sección de noticias y, haciendo uso de las herramientas incorporadas en el framework utilizado, se pudo implementar un sistema de autenticación y otorgación de permisos. <br> <br>
Esto nos lleva a que, a pesar de las dificultades en el desarrollo, principalmente causadas por la implementación de algunas API's y la integración de una IA capaz de generar resúmenes a partir de las diferentes fuentes ingresadas en la plataforma, el proceso nos permitió poner en práctica los distintos contenidos y las pautas de diseño vistas en clases. Como grupo, consideramos que el proyecto nos otorgó un valioso conocimiento sobre frameworks, trabajo colaborativo y la importancia de seguir el enfoque MTV (Model-Template-View) en el caso del framework utilizado que es Django. Este aprendizaje representa un gran avance en nuestra comprensión de los conceptos estudiados en el ramo de *Análisis y Diseño de Software* (INF236).