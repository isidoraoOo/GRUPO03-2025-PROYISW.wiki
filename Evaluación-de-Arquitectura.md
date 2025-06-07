# Identificación de *Concerns*, el impacto en los *atributos de calidad* y en las *decisiones de arquitectura*

## Concern N°1
El sistema debe ser capaz de trabajar con un volumen creciente de fuentes sin que la velocidad de respuesta del filtrado ni de la petición de fuentes se vea significativamente afectada. Por otra parte, eventualmente a los stakeholders les interesa que el sistema se amplíe en cuanto a funcionalidades, permitiendo la realización de boletines, integrando más herramientas de recopilación de datos, de procesamiento de información, entre otros.

+ **Atributos afectados:**
  - Escalabilidad: Manejar un volumen creciente de fuentes requiere que el sistema pueda crecer sin degradarse.
  - Rendimiento: La velocidad de respuesta debe mantenerse estable a medida que aumentan las fuentes.
  - Extensibilidad: La necesidad de añadir funcionalidades futuras exige un diseño flexible. 

+ **Decisiones de arquitectura:** 
  - Bases de datos distribuidas: El particionamiento en función de las temáticas permite escalar el almacenamiento de fuentes sin saturar una única BD.
  - Servicios débilmente acoplados: Facilitan la integración de nuevas funcionalidades sin afectar las existentes.



## Concern N°2

El sistema debe garantizar la integridad de las fuentes y datos que se utilizan para la generación de boletines, impidiendo la manipulación maliciosa tanto de su contenido, como de su almacenamiento dentro de la base de datos. Para ello, tiene que asegurar que solo las personas autorizadas por la institución puedan trabajar con ellas.

+ **Atributos afectados:**
  - Seguridad: Debe proteger los recursos del acceso de personajes externos a la organización.
  - Privacidad: Solo personal autorizado debe acceder a datos sensibles.


+ **Decisiones de arquitectura:** 
  - Implementar sistema de control de acceso: Define quién puede ingresar a la aplicación web.
  - Separación de funcionalidades por roles y permisos: Limita acciones críticas a usuarios específicos.
  - Registros de auditoría: Ayudan a rastrear cambios y mantener la integridad.



## Concern N°3

La interfaz de usuario del sistema debe ser clara y fácil de usar, de manera que le permita a las bibliotecarias hacer su trabajo de forma eficiente.

+ **Atributos afectados:**
  - Usabilidad: La interfaz debe ser intuitiva para maximizar eficiencia en el trabajo diario.
  - Adaptabilidad: Permite que el sistema atienda a diversidad de usuarios.

+ **Decisiones de arquitectura:** 
  - Implementación de API de traducción: Permite cambiar idiomas sin reescribir código.
  - Diseño intuitivo: Reduce la curva de aprendizaje y errores en el uso.



# Análisis de diseño

Se evaluará de forma individual cómo nuestro sistema actual aborda los requisitos que cada concern propone o, de ser necesario, los cambios que deben ser realizados para ello.

### Concern N°1

Actualmente se está usando la base de datos **PostgreSQL**, gestionada mediante **pgAdmin**. Para abordar el _concern #1_, será necesario aplicar una estrategia de **sharding** para poder distribuir los datos en varias tablas o bases de datos. Esto facilitará el escalado horizontal, permitiendo manejar un mayor volumen de datos sin comprometer el rendimiento.

Por otra parte, nuestra aplicación se construye bajo una **arquitectura modular** en conjunto a un **patrón MVT** (Model–View–Template), con el framework **Django** y el lenguaje de programación **Python**. El proyecto está dividido en módulos separados; aplicaciones que representan una única funcionalidad donde cada una tiene sus propios modelos, vistas, y templates. De esta forma, cada funcionalidad está aislada y se puede trabajar de forma independiente, favoreciendo la mantenibilidad y permitiendo que el sistema admita la adición de nuevas funcionalidades de forma sencilla, lo que permite abordar la última preocupación del _concern #1_. Esto no quita el hecho que todas las aplicaciones se despliegan en conjunto. 

### Concern N°2

En cuanto al _concern #2_ no se deberá cambiar el actual diseño del sistema, ya que este incluye mecanismos adecuados para abordarlo, así como son la implementación de un sistema de autenticación (**LogIn**) y la separación de funcionalidades según roles de usuario, lo  que permite controlar el acceso a las distintas partes del sistema. Sin embargo, para la completitud de la seguridad, y para detectar errores o manipulaciones maliciosas, se decidió que es necesario implementar logs estructurados para rastrear acciones críticas. De esta forma, cuando un usuario realice un cambio que afecte los datos, esta acción queda registrada con su fecha, autor, dato afectado, y cambio realizado. 

### Concern N°3

Finalmente, para el concern #3, se deberán integrar APIs de traducción automática, permitiendo así el soporte multilingüe, además de modificaciones en front-end para potenciar la usabilidad e intuitividad, pero que no afectan de alguna forma las decisiones de arquitecturas del proyecto.


# Trade-offs y riesgos

## Escalabilidad v/s Disponibilidad
Implementación de sharding permitiendo distribuir grandes volúmenes de datos en una arquitectura de microservicios, mejorando el rendimiento y escalabilidad horizontal, pero afectando la disponibilidad y consistencia de los datos.

 - **Riesgo 1**: Si un shard falla, los datos de ese fragmento dejarán de estar disponibles temporalmente hasta solucionar dicha falla.
   -  _**Mitigación**_: Implementar replicación entre shards para tener una mayor disponibilidad, por sí un shard falla.

 - **Riesgo 2**: Mayor dificultad para mantener y monitorear múltiples shards.
   - _**Mitigación**_: Uso de herramientas de gestión de clusters como MongoDB Atlas.


## Seguridad v/s Mantenibilidad

Minimizar los endpoints expuestos en el software o dividir funcionalidades entre servicios para mejorar la seguridad, pero llegando a dificultar la depuración y mantenimiento del sistema.

- **Riesgo 1:** Exposición accidental o malintencionada de información sensible.
  - _**Mitigación**_: Cifrado en tránsito y en reposo, control de acceso granular.

- **Riesgo 2:** Un usuario puede acceder a funcionalidades que no le corresponden.
  - _**Mitigación:**_ Revisión rigurosa de permisos y roles de los usuarios.


## Usabilidad v/s Rendimiento

La implementación de una API de traducción automática favorece en la usabilidad de la aplicación; se vuelve más accesible para usuarios que no manejan el español. Sin embargo, el rendimiento de la aplicación dependerá del rendimiento de la API a implementar.  

- **Riesgo**: El sistema podría demorar considerablemente en responder a las solicitudes del usuario.

  - _**Mitigación**_: Realizar una migración a una API de pago (financiada por la empresa FIA), que permita la traducción de diversos archivos .pdf y de la página en sí misma (aunque este último se puede mitigar mediante una extensión del navegador) a diversos idiomas, de tal manera que permita un mayor alcance a nivel internacional por parte del rubro agrícola.


# Evaluación de las _Historias de Usuario_

Durante el Hito 3, se realizaron pruebas funcionales sobre las historias de usuario desarrolladas, centradas principalmente en:

- Traducción de texto y documentos PDF, mediante una API de traducción proporcionada por Azure, en su versión gratuita y limitada. Las pruebas permitieron verificar la funcionalidad básica de la traducción, pero revelaron debilidades en el manejo de errores, tiempos de respuesta y dependencias con el servicio externo.

- Control de accesos mediante autenticación y asignación de roles, lo cual permitió validar que los usuarios podían ingresar al sistema según su tipo. Sin embargo, se identificó que usuarios no autorizados podrían ver o intentar ejecutar acciones que no les corresponden, lo que expuso un problema de autorización.


# Modificaciones de artefactos y código

## HU8 a modificar: Traducción Automática

 + **Modificación a realizar**: Se propone migrar desde la versión gratuita a una API de traducción de pago proporcionada por Azure, la cual será financiada por la empresa FIA. Esta modificación permitirá superar las limitaciones actuales en términos de capacidad, velocidad y estabilidad del servicio de traducción. Para ello, será necesario realizar ajustes tanto en el backend (específicamente en views.py, donde se realiza la llamada a la API), como en el frontend, asegurando una correcta integración de la nueva funcionalidad para los usuarios.

+ **Rationale**: Esta decisión responde al concern de usabilidad y mejora la disponibilidad y confiabilidad del sistema. La versión gratuita de la API presenta restricciones de cuota y tiempos de respuesta variables, lo que afecta negativamente la experiencia del usuario final. La migración a un servicio más robusto garantiza una mejor respuesta, soporta mayor volumen de texto y permite ofrecer traducciones más eficientes y consistentes, especialmente en entornos de producción.

## HU11 modificada: Gestión de Roles y Permisos

 + **Modificación realizada**: Se incorporó la validación de permisos en el template y también para la [view.py](http://view.py/) en las aplicaciones de “enterSources” y “summaries”, mediante la instrucción ‘@permission_required’, evitando que los usuarios sin autorización puedan ejecutar funcionalidades como “Ingresar Fuentes” o “Realizar resúmenes”.

+ **Rationale**: Esta decisión surge como respuesta al concern de seguridad, identificado como crítico en la evaluación arquitectónica. Si bien la autenticación ya estaba implementada, la autorización por rol no estaba integrada de forma coherente en todas las capas del sistema. Al aplicar permisos a nivel de vistas y plantillas, se refuerza la protección contra accesos indebidos.


# Registro de trabajo

### **Identificación de 3 Concern**

+ _**tiempo:**_ 1h

+ _**Isidora**_

### Consecuencias en los atributos de calidad y decisiones de arquitectura

+ _**tiempo:**_ 1h

+ _**María**_

### Diseño y requisitos derivados de los concerns

+ _**tiempo**_: 3h

+ _**María, Isidora, Rodrigo, Alondra**_

### Trade-offs y riesgos 

+ _**tiempo:**_ 1h

+ _**Rodrigo**_

### Evaluación HUs

+ _**tiempo**_: 1:30h

+ _**Rodrigo, Isidora**_

### Actualización de artefactos y código 

+ _**tiempo**_: 2:30h

+ **_Alondra_**

## Tiempo total estimado: 10 horas. 