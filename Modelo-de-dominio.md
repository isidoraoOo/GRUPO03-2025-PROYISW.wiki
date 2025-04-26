**[Home](Home)**

# 2025-01 | Ingeniería de Software

## Modelo de dominio:

![](https://github.com/Ponquesitoo/A-D/blob/f9038ea58b9601dbf13b61555070268f39408f88/Images/mod_dom_isw.png)

### **Actualización:**

#### **Clases y sus atributos**
+ Se agregó dos nuevos atributos a la clase "Fuentes de Información", los cuales son: Idioma_original y Tipo_importacion, que respectivamente se refieren a el idioma original del texto (antes de traducirse) y al tipo de archivo de la fuente.
+ Se agregó un atributo "Rol" a la clase "Usuario".
+ Se creó la clase "Historial Usuario", encargada de almacenar las fechas de cada consulta realizada a una fuente de información.

#### **Asociaciones:**
Hay dos nuevas asociaciones, entre "Usuario" e "Historial Usuario" y entre "Historial Usuario" y "Fuentes de información".
+ Un usuario posee un historial de usuario que almacena ninguna o muchas fuentes de información.

***
# 2024-02 | Análisis y Diseño de Software

## Modelo de dominio:

![Modelo de Dominio](https://i.imgur.com/2JnIIIy.png)

### **Especificaciones:**

#### **Clases y sus atributos:**
+ Usuario ()
+ Solicitud (Fecha_Solicitud, Localidad, Temática)
+ Criterios (Parametros)
+ Fuentes de información (Tema, Fecha_info, Origen)
+ Boletín (Nombre, Tema_Boletín, Fecha_Publicación)

#### **Asociaciones:**
+ Un usuario puede realizar una o ninguna solicitud; una solicitud debe ser realizada por un usuario
+ Una solicitud puede contemplar uno a muchos criterios; un criterio debe estar en una solicitud
+ Una solicitud realiza un boletin; un boletín responde a una solicitud
+ Un criterio puede seleccionar una a muchas fuentes de información en su filtrado; una fuente de información puede clasificar en uno o muchos criterios
+ Una fuente de información puede utilizarse en ningún o en muchos boletines; un boletin puede respaldarse en muchas fuentes de información

### **Consideraciones:**
- En el software se asume que al menos una fuente de información cumplirá con el criterio, de lo contrario, se escojera aquella fuente que se asemeje mas a dichos criterios.