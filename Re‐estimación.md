# Escala de Story Points

### Anterior escala de Story Points
La escala que se definió originalmente para el proyecto se puede encontrar en el siguiente enlace: <br>
> [Escala de Estimación - Story Points y Human Hours](Escala-de-Estimación)
<br>
Esta escala se creó en el Hito 2 en base a especulaciones respecto al trabajo que requeriría cada tarea y el desempeño que el equipo presentaría en cuanto al proyecto. En la práctica estas suposiciones distaron del esfuerzo real que fue necesario para llevar a cabo las distintas labores, por ello, se establece aquí una nueva escala revisada en base a la experiencia empírica obtenida a lo largo de la realización del proyecto.

### Nueva escala de Story Points

| Story Point | HH Estimadas | Descripción                                            |
|-------------|--------------|--------------------------------------------------------|
| 1           | 0-2 HH       | Tarea trivial o muy fácil, sin esfuerzo significativo. |
| 3           | 2-6 HH       | Moderada, con poco riesgo o dependencias pero que requiere esfuerzo.              |
| 5           | 6-12 HH      | Moderada-Alta, puede incluir necesidad de lógica, validaciones, incertidumbre y exigir tiempo.           |
| 8           | 12-20 HH     | Compleja, con integración o pruebas requeridas y la implicación de varios criterios.        |
| 11          | +20 HH     | Muy compleja, lógica avanzada o colaboración necesaria.|


## Justificación
En la práctica nos dimos cuenta que emplear un sistema tan pauteado, como era el de 10 niveles de SP con sus horas humano fijamente definidas, era impráctico e ineficiente para la estimación. Por una parte, tener una gran cantidad de niveles dentro de la escala dificulta innecesariamente el llegar a acuerdos en las estimaciones grupales, puesto que otorga un abanico de posibilidades muy amplío y definido para un trabajo inherentemente especulativo. Muchos de los niveles terminan siendo prescindibles, en cuanto las diferencias que presentan con otros en cuanto a definición y horas humanas son mínimas, por lo que las tareas que podrían pertenecer a ellos terminan cayendo en otros niveles más altos para evitar la sub-estimación. Además, genera una escala poco intuitiva que mediante sus SP entrega poca información sobre el esfuerzo que requiere, es decir, es siempre necesario acudir a su definición en los primeros momentos. <br>
Sumado a ello, notamos que las estimaciones iniciales únicamente contemplan el esfuerzo que requiere el desarrollo del código para implementar la historia de usuario, y no consideran los procesos de diseño, pruebas u otros que puedan requerir. <br>
Por ello decidimos cambiarnos a una escala de tipo **1 - 3 - 5 - 8 - 11**. Esta nueva escala soluciona el problema principal, simplificando la escala de diez niveles a cinco más representativos con marcos más amplíos que permiten acojer las adiciones de tiempo y esfuerzo que podrían pasarse por alto dentro de las estimaciones.

## Reestimación de las HU
Se ajustaron los Story Points asignados a cada HU en función a las modificaciones realizadas a la escala. Estas valoraciones fueron realizadas en el equipo mediante el sistema de Planning Poker, hasta que conjuntamente se consideraron las más apropiadas. <br>
La re-estimación también se puede encontrar en los [Issues](https://github.com/isidoraoOo/GRUPO03-2025-PROYISW/issues) del proyecto como comentario de cada una de las historias de usuario.

| **Historia de Usuario**                         | **Estimación Original (SP)** | **Estimación Revisada (SP)** | **Justificación** |
|-------------------------------------------------|------------------------------|-------------------------------|--------------------|
| **HU07 - Importación de datos externos**        | 6                            | 11                             | Este nivel medio-bajo no reflejaba adecuadamente el esfuerzo real involucrado. Esta funcionalidad requeriría cambios en la base de datos, en la forma que se manejan archivos desde la lógica de la aplicación, verificación e integración de fuentes de origenes externos, podría incluir la necesidad de convertir tipos de archivo en otro, entre otros. Por ello, consideramos que más que ser un esfuerzo moderado, es más bien exigente en cuanto a tiempo, recursos, esfuerzo, trabajo, herramientas y capacidades técnicas. |
| **HU08 - Traducción Automática**                | 7                            | 8                             | La estimación original ubicaba esta historia en un nivel de complejidad media-alta. En la nueva escala, un SP de 8 refleja con mayor precisión el trabajo técnico requerido para la integración de sistemas de traducción, validación y pruebas, sin sobredimensionar el esfuerzo. En cuanto a esfuerzo, correspondería a un nivel 8, sin embargo, en sus iteraciones nos dimos cuenta que para una correcta implementación harían falta herramientas y APIs de paga, lo que añade una carga significativa y con ello podría considerarse su paso a un nivel 11. |
| **HU09 - Historial de fuentes revisadas**       | 4                            | 8                             | Originalmente ubicada en un punto intermedio bajo, esta tarea moderada-alta se ajusta mejor al SP 8, pues implica manejo de queries, la lógica de por cuánto tiempo es necesario mantener los historiales, si los historiales son visibles para todos los usuarios, o si cada uno tendrá el suyo propio, entre otras consideraciones que se han de tener que incrementan la dificultad inicial. |
| **HU10 - Clasificación de información**         | 5                            | 5                             | Esta HU ya se encontraba cerca de un punto de transición en la escala antigua. Se mantiene su nivel en SP 5, ya que representa una tarea de dificultad media. La revisión fue más de tipo representacional. |
| **HU11 - Gestión de usuarios**                  | 6                            | 5                             | Aunque inicialmente marcada con SP 6, su esfuerzo real no llega a justificar un nivel alto. En la nueva escala, se asigna un SP 5, apropiado para tareas con lógica y estructura pero sin alta complejidad o integración crítica. |

## Precisión de la escala original

Durante la implementación posterior de las historias de usuario estimadas en el **Hito 2**, se identificaron desviaciones relevantes entre las estimaciones originales y el esfuerzo real requerido. **HU07** y **HU09** fueron claramente subestimadas, ya que no se contemplaron aspectos técnicos como integraciones complejas, transformaciones de datos o gestión avanzada de historiales. **HU08** presentó una estimación parcialmente precisa, pero fue afectada por dependencias externas no previstas (como APIs de pago), lo que sugiere una subestimación leve. En contraste, **HU10** y **HU11** fueron estimadas con precisión, ya que su alcance y dificultad fueron bien comprendidos desde el inicio. Estos hallazgos refuerzan la necesidad del cambio a una escala de estimación más representativa y flexible, como la adoptada posteriormente (1-3-5-8-11).  <br>

| **Historia de Usuario** | **Estimación en Hito 2** | **Precisión Posterior** | **Observación** |
|--------------------------|---------------------------|--------------------------|------------------|
| **HU07**                 | Subestimada               | Baja precisión           | Ignoró complejidades de integración y archivos. |
| **HU08**                 | Parcialmente precisa      | Margen de error leve     | No consideró limitaciones de APIs externas. |
| **HU09**                 | Subestimada               | Baja precisión           | Subestimó lógica de visibilidad, retención y diseño. |
| **HU10**                 | Acorde                    | Alta precisión           | Bien delimitada, sin desviaciones técnicas. |

<br> Finalmente, aunque en teoría la escala ofrecía mayor granularidad, esta fineza resultó contraproducente en la práctica: generaba ambigüedad, sobreanálisis y dificultades para alcanzar consensos en sesiones de planificación. Además, la tendencia a agrupar tareas en niveles superiores distorsionaba la escala y la volvía poco intuitiva. <br>

La nueva escala, en cambio, facilitó las discusiones grupales, obligó a considerar con más seriedad los saltos de esfuerzo, y permitió que cada nivel representara mejor una categoría de complejidad y trabajo real. También hizo más natural incorporar factores que antes quedaban fuera de la estimación —como diseño, pruebas, o herramientas externas— y que ahora podían contemplarse al seleccionar un nivel más amplio y representativo.