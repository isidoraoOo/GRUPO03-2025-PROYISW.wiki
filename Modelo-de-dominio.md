**[Home](Home)**
## Modelo de dominio:

![Modelo de Dominio](https://i.imgur.com/2JnIIIy.png)

### **Especificaciones:**<br>

#### **Clases y sus atributos:**<br>
+ Usuario ()
+ Solicitud (Fecha_Solicitud, Localidad, Temática)
+ Criterios (Parametros)
+ Fuentes de información (Tema, Fecha_info, Origen)
+ Boletín (Nombre, Tema_Boletín, Fecha_Publicación)

#### **Asociaciones:**<br>
+ Un usuario puede realizar una o ninguna solicitud; una solicitud debe ser realizada por un usuario
+ Una solicitud puede contemplar uno a muchos criterios; un criterio debe estar en una solicitud
+ Una solicitud realiza un boletin; un boletín responde a una solicitud
+ Un criterio puede seleccionar una a muchas fuentes de información en su filtrado; una fuente de información puede clasificar en uno o muchos criterios
+ Una fuente de información puede utilizarse en ningún o en muchos boletines; un boletin puede respaldarse en muchas fuentes de información