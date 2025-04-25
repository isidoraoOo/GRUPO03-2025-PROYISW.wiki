**[Home](Home)**

# 2025-01 | Ingeniería de Software
## Actores relevantes y Diagrama de contexto:

### **Actores:**
<p>

Hemos agregado un nuevo actor, "Fuentes externas". <br>
- Usuario: encargados de las fuentes de información/ bibliotecóloga <br>
- Fuentes de información <br>
- Dirección / Administración <br>
- Fuentes externas <br>

</p>

### **Diagrama de Contexto:**

<p>

![](https://github.com/Ponquesitoo/A-D/blob/05477ed3a7a06c119edfdd4f9a8d2e69e620b9b4/Images/diagrama_contexto_ISW.png)<br><br>

### Especificaciones:
Se mantendrá las especificaciones planteadas anteriormente, agregándose la correspondiente al nuevo actor.
- Fuentes externas: El software VIGIFIA ahora puede recibir información desde archivos estructurados (CSV, Excel, JSON). Esta funcionalidad permite ampliar la base de datos de fuentes sin ingreso manual, facilitando la actualización y mantención del contenido.
</p>

***

# 2024-02 | Análisis y Diseño de Software
## Actores relevantes y Diagrama de contexto:

### **Actores:**
<p>
- Usuario: encargados de las fuentes de información/ bibliotecóloga <br>
- Fuentes de información <br>
- Dirección / Administración <br>

</p>

### **Diagrama de Contexto:**

![](https://github.com/Ponquesitoo/A-D/blob/d0a630efcad148f1dd0eda2c545680b01fb6ef5b/Images/Diagrama%20de%20contexto.PNG)<br><br>

### **Especificaciones:**

+ Dirección: La dirección que está a cargo de la toma de decisiones, dependiendo de sus necesidades, ingresará los parámetros que recibirá el software VIGIFIA, y con esto realizará sus respectivos filtros a las distintas fuentes de información para posteriormente generar el boletín.<br>

+ Bibliotecólogas: Son las encargadas de ingresar las distintas fuentes de información con las que trabajara el software.<br>

+ Fuentes de información: El software VIGIFIA, extraerá las ideas principales de cada fuente de información, dependiendo de los parámetros que haya ingresado la dirección, y filtrando las mejores ideas extraídas el software las almacenara para la posterior generación de boletín.<br>
OBS: Esto funciona, debido a que las fuentes de información están almacenadas en un .txt, externo al software VIGIFIA, se adopta este enfoque para facilitar la modificación de fuentes de información.<br>

+ Boletín: El boletín es generado por el software VIGIFIA, y este contiene diversos tipos de información de diferentes fuentes, y una vez creado estará visible para cualquier persona en la pagina web.