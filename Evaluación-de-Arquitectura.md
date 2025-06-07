# Identificación de *Concerns*, el impacto en sus *atributos de calidad* y en las *decisiones de arquitectura*

## Concern N°1
El sistema debe ser capaz de trabajar con un volumen creciente de fuentes sin que la velocidad de respuesta del filtrado ni de la petición de fuentes se vea significativamente afectada. Por otra parte, eventualmente a los stakeholders les interesa que el sistema se amplíe en cuanto a funcionalidades, permitiendo la realización de boletines, integrando más herramientas de recopilación de datos, de procesamiento de información, entre otros.

+ **Atributos afectados:**
  - Escalabilidad.
  - Rendimiento.
  - Mantenibilidad.
  - Extensibilidad
  - Disponibilidad

+ **Decisiones de arquitectura:** 
  - Implementar sistema de control de acceso.
  - Separación de funcionalidades por roles y permisos.


## Concern N°2

El sistema debe garantizar la integridad de las fuentes y datos que se utilizan para la generación de boletines, impidiendo la manipulación maliciosa tanto de su contenido, como de su almacenamiento dentro de la base de datos. Para ello, tiene que asegurar que solo las personas autorizadas por la institución puedan trabajar con ellas.

+ **Atributos afectados:**
  - Seguridad.
  - Privacidad.
  - Mantenibilidad.

+ **Decisiones de arquitectura:** 
  - Implementar sistema de control de acceso.
  - Separación de funcionalidades por roles y permisos.


## Concern N°3

La interfaz de usuario del sistema debe ser clara y fácil de usar, de manera que le permita a las bibliotecarias hacer su trabajo de forma eficiente.

+ **Atributos afectados:**
  - Usabilidad.
  - Adaptabilidad.

+ **Decisiones de arquitectura:** 
  - Implementación de API de traducción.
  - Diseño de interfaz intuitiva


# Abordamiento

# Trade-offs y riesgos

