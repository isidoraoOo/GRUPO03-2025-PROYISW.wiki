El objetivo principal de nuestro proyecto se fundamenta en la optimización de la búsqueda y selección de fuentes en el proceso de creación de boletines. A lo largo del desarrollo de la aplicación se documentaron diversas historias de usuario que describían funcionalidades que, a nuestro criterio, aportaban algún tipo de valor para el cumplimiento de dicho propósito. Entre ellas se encuentran:
> * Ingreso de fuentes a la plataforma
> * Generación de resúmenes de las fuentes
> * Selección de fuentes en base a parámetros específicados
> * Asignación de roles y permisos
> * Archivo de solicitudes pasadas
> * Blog de noticias actuales
Lamentablemente, no logramos alcanzar a implementar todas de manera idónea en el resultado final. 

 <br>
Algunos aspectos que lograron ser trabajados corresponden a la conexión de la plataforma con una base de datos, de forma tal que la aplicación permite ingresar registros dentro de las tablas correspondientes, con sus diversos atributos según es adecuado, además de recuperar la información de ellas y mostrarla en la aplicación; más específicamente, se recupera una selección de tuplas filtradas en función de las categorías indicadas en el buscador de la plataforma web. 
Así mismo, fue posible conectar las interfaces de APIS con nuestra aplicación. Entre ellas se destaca la generación automática de resúmenes para las fuentes ingresadas. Haciendo uso de las herramientas incorporadas en el framework utilizado, se pudo también implementar un sistema de autenticación y otorgación de permisos para los usuarios. 
<br> <br>

Esto nos lleva a concluir que, a pesar de las dificultades en el desarrollo, principalmente causadas por la implementación de algunas API's y la integración de una IA capaz de generar resúmenes a partir de las diferentes fuentes ingresadas en la plataforma, el proceso nos permitió poner en práctica los distintos contenidos y las pautas de diseño vistas en clases. Como grupo, consideramos que el proyecto nos otorgó un valioso conocimiento sobre frameworks, trabajo colaborativo y la importancia de seguir el enfoque MTV (Model-Template-View) en el caso del framework utilizado que es Django. Este aprendizaje representa un gran avance en nuestra comprensión de los conceptos estudiados en el ramo de *Análisis y Diseño de Software* (INF236).

<br>

A continuación se adjunta la [Matriz de Trazabilidad]( https://docs.google.com/spreadsheets/d/1REPdXGDNdgzCfHmGjrqlLOrzyqiJM22Bjqqjuj1_B5w/edit?usp=drivesdk), con la cual es posible visualizar las funcionalidades de la aplicación y sus relaciones con las necesidades funcionales detectadas, su nivel de cumplimiento, entre otros detalles que pueden ser relevantes para la comprensión del resultado.