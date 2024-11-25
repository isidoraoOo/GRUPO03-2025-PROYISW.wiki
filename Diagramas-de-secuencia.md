**[Home](Home)**

### Diagrama de Secuencia 1

+ [Historia de usuario 1](https://github.com/isidoraoOo/GRUPO03-2024-PROYINF/issues/2#issuecomment-2380879461)<br>
El diagrama de secuencia corresponde a la primera historia de usuario que se encuentra en la sección Issues; esta corresponde al registro de nuevas fuentes de información y su manejo. Antes de realizar una inserción exitosa del software a su base de datos, esta verifica si ya se encuentra registrada, en caso que no lo esté, el software cataloga la fuente y procede a almacenarla junto a sus categorías. <br>


[![Diagramas-de-secuencia-drawio-3.png](https://i.postimg.cc/ryHH7g8G/Diagramas-de-secuencia-drawio-3.png)](https://postimg.cc/s1pKhYG1)


***

### Diagrama de Secuencia 2
+ [Historia de usuario 2](https://github.com/isidoraoOo/GRUPO03-2024-PROYINF/issues/3#issuecomment-2381022230)<br>
En el diagrama a continuación se ilustra la segunda historia de usuario. Una vez que se ha realizado la selección de las fuentes (según el diagrama de HU3), estas se rescatan de la base de datos. A continuación, las fuentes son enviadas al sintetizador, que es la parte del software encargada de generar un resumen para cada una de ellas. Finalmente, los resúmenes son devueltos a las bibliotecólogas (usuarios).

[![IMG-20241001-WA0002.jpg](https://i.postimg.cc/W3PT7FLg/IMG-20241001-WA0002.jpg)](https://postimg.cc/4KwDf33x)

***

### Diagrama de Secuencia 3
+ [Historia de usuario 3](https://github.com/isidoraoOo/GRUPO03-2024-PROYINF/issues/4#issuecomment-2381056208)<br>
El diagrama, en relación a la tercera historia de usuario, ilustra el evento de selección de fuentes. Por parte de la direccion de FIA se realiza una solicitud de selección, a lo cual el software debe retornar una seleccion de aquellas fuentes que sean mas relevantes y pertinentes de acuerdo a dichos parametros. Para ello, el programa considera rangos de similitud, es decir, si ingresara como parámetro "rosado", el rango podría incluir desde "rosa pastel" a "fucsia". Luego, si el usuario esta de acuerdo con los rangos de similitud entregados por el software, realiza una confirmación para que el sistema comience con la búsqueda en la base de datos, filtrando aquellas que coinciden con las categorías especificadas. Finalmente, VIGIFIA devuelve y almacena una lista de las fuentes de información que cumplen con los parámetros establecidos.

[![HU3-diagrama.png](https://i.postimg.cc/nrPcvpYs/HU3-diagrama.png)](https://postimg.cc/m17s4xnR)

***

### Diagrama de Secuencia 4
+ [Historia de usuario 4](https://github.com/isidoraoOo/GRUPO03-2024-PROYINF/issues/5#issue-2598439549)<br>
En el diagrama se grafica la cuarta historia de usuario, enfocada en la gestión de cuentas, roles y permisos. 
Cuando un nuevo usuario requiere acceso, el administrador —en este caso, el director— ingresa al panel de administración de Django para crear la cuenta correspondiente. Durante este proceso, define los permisos específicos que asignará al usuario, a quien finalmente proporciona las credenciales de acceso al sistema.
Luego, los usuarios ingresan al sistema autenticándose en el login de la página exitosamente, con lo que se les conceden las facultades pertinentes a su rol, permitiéndoles únicamente el acceso a las funcionalidades autorizadas.

[![H4-drawio.png](https://i.postimg.cc/ZRsVfwQ7/H4-drawio.png)](https://postimg.cc/7G73hnw0)

***

### Diagrama de Secuencia 5
+ [Historia de usuario 5](https://github.com/isidoraoOo/GRUPO03-2024-PROYINF/issues/8#issue-2641312394)<br>
El diagrama corresponde a la quinta funcionalidad de la aplicación, la cual corresponde al almacenamiento de solicitudes pasadas. Al momento de ingresar una solicitud, se van almacenando los parámetros ingresados, el listado de fuentes seleccionadas y sus respectivos resúmenes, lo que le permite al usuario consultar dicha información posteriormente.

![HU5](https://i.imgur.com/vCyZMZu.png)

***

### Diagrama de secuencia 6
+ [Historia de ususario 6](https://github.com/isidoraoOo/GRUPO03-2024-PROYINF/issues/11#issue-2692233713)<br>
En el diagrama se representa la sexta historia de usuario, enfocada en el apartado de novedades con el que contará el software. Al momento de ingresar a la aplicación, el usuario puede ver un apartado de útlimas noticias referentes al rubro agrícola. Luego, si alguna de ellas es de su interés, puede hacer "click" sobre ella y la aplicación se encargará de redireccionarlo a la fuente de origen.

![HU6](https://i.postimg.cc/Gh9Dvpc1/Historia-de-usuario-6-drawio.png)