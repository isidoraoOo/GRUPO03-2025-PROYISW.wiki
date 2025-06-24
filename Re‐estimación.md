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
| 5           | 6-10 HH      | Moderada-Alta, puede incluir necesidad de lógica, validaciones, incertidumbre y exigir tiempo.           |
| 8           | 10-16 HH     | Compleja, con integración o pruebas requeridas y la implicación de varios criterios.        |
| 11          | 16-24 HH     | Muy compleja, lógica avanzada o colaboración necesaria.|


## Justificación
En la práctica nos dimos cuenta que emplear un sistema tan pauteado, como era el de 10 niveles de SP con sus horas humano fijamente definidas, era impráctico e ineficiente para la estimación. Por una parte, tener una gran cantidad de niveles dentro de la escala dificulta innecesariamente el llegar a acuerdos en las estimaciones grupales, puesto que otorga un abanico de posibilidades muy amplío y definido para un trabajo inherentemente especulativo. Muchos de los niveles terminan siendo prescindibles, en cuanto las diferencias que presentan con otros en cuanto a definición y horas humanas son mínimas, por lo que las tareas que podrían pertenecer a ellos terminan cayendo en otros niveles más altos para evitar la sub-estimación. Además, genera una escala poco intuitiva que mediante sus SP entrega poca información sobre el esfuerzo que requiere, es decir, es siempre necesario acudir a su definición en los primeros momentos. <br>
Sumado a ello, notamos que las estimaciones iniciales únicamente contemplan el esfuerzo que requiere el desarrollo del código para implementar la historia de usuario, y no consideran los procesos de diseño, pruebas u otros que puedan requerir. <br>
Por ello decidimos cambiarnos a una escala de tipo **1 - 3 - 5 - 8 - 11**. Esta nueva escala soluciona el problema principal, simplificando la escala de diez niveles a cinco más representativos con marcos más amplíos que permiten acojer las adiciones de tiempo y esfuerzo que podrían pasarse por alto dentro de las estimaciones.

## Reestimación de las HU
Se ajustaron los Story Points asignados a cada HU en función a las modificaciones realizadas a la escala. Estas valoraciones fueron realizadas en el equipo mediante el sistema de Planning Poker, hasta que conjuntamente se consideraron las más apropiadas. <br>
La re-estimación se puede encontrar en los [Issues](https://github.com/isidoraoOo/GRUPO03-2025-PROYISW/issues) del proyecto como comentario de cada una de las historias de usuario, para una comparativa visual más cómoda.