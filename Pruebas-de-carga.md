## 1. Prueba LogIn
Se simularon dos escenarios: 200 usuarios intentando iniciar sesión en una ventana de 15 segundos y 100 usuarios intentando iniciar sesión en un plazo de 30 segundos. Esta prueba se compone de un request _GET_ y otro de tipo _POST_, para los que se esperaban 1 y 2 segundos de tiempo de respuesta promedio, respectivamente. En ambos escenarios se usaron los mismos parámetros.

* **200 usuarios en 15 segundos**:   
_Response Time Graph_
<img width="1133" alt="200_15_v2_graph" src="https://github.com/user-attachments/assets/5588a3bf-38dc-48f9-9b47-6de1b6406e80" />  

* **100 usuarios en 30 segundos**:   
_Response Time Graph_   
<img width="1133" alt="100_30_v2_graph" src="https://github.com/user-attachments/assets/fea08243-7ad7-41c9-bf3d-37bb35772b70" />  

### Resultados:
Se puede notar que el sistema no responde como se espera frente a una carga usuaria importante, los resutltados están lejos de ser eficientes. La solicitud de tipo _POST_ se bloquea en un momento determinado, mientras que la de tipo _GET_ sigue mandando solicitudes.  
Por el contrario, bajo una carga modera y realista de usuarios el sistema se comporta de manera mucho más eficiente. La solicitud de tipo _GET_ es constante, con un tiempo de respuesto mucho menor al esperado, mientras que la de tipo _POST_ se comporta de manera lineal, alejandose del resultado esperado.


***
## 2. Prueba Select
Se simularon dos escenarios: 200 usuarios intentando buscar fuentes en una ventana de 15 segundos y 100 usuarios intentando buscar fuentes en un plazo de 30 segundos. La prueba se compone de un request _GET_ y otro de tipo _POST_, para los que se esperaban 1 y 2 segundos de tiempo de respuesta promedio, respectivamente. En ambos escenarios se usaron los mismos parámetros.  
* **200 usuarios en 15 segundos**:  
_Response Time Graph_   
<img width="1133" alt="200_15_v2_graph" src="https://github.com/user-attachments/assets/37a24895-1419-4cca-8f72-3e7b237284c6" />

* **100 usuarios en 30 segundos**:  
_Response Time Graph_   
<img width="1133" alt="Response Time Graph 100_30" src="https://github.com/user-attachments/assets/fb01e5d4-84b2-4115-b479-a224627750d6"/>  

### Resultados:  
Se comporta de manera similar que el _LogIn_. EL sistema responde de manera deplorable frente a una mayor carga de usuarios. Se presentan caídas bruscas que pueden representar errores en el sistema, además de tener tiempos de respuesta ineficientes.  
Frente a una carga reducida, el sistema se encuentra en sus rangos de respuesta esperados.

***
## 2. Prueba Insert
Se simularon dos escenarios: 200 usuarios intentando ingresar una fuente en una ventana de 15 segundos y 100 usuarios intentando ingresar una fuente en un plazo de 30 segundos. La prueba se compone de dos request _GET_ y otro de tipo _POST_, para los que se esperaban 1 y 2 segundos de tiempo de respuesta promedio, respectivamente. En ambos escenarios se usaron los mismos parámetros.
* **200 usuarios en 15 segundos**:  
<img width="1133" alt="Response Time Graph_200_15_" src="https://github.com/user-attachments/assets/58a75fcf-825b-47d2-8a09-246fd6b68dd5" />

* **100 usuarios en 30 segundos**:  
<img width="1133" alt="Response Time Graph 100_30_" src="https://github.com/user-attachments/assets/41403053-749a-41d9-aa2d-4889095fd3b8" />

### Resultados:  
Nuevamente, las cargas se comportan como fue visto con anterioridad. La solicitud _Insert GET_ es la encargada de mostrar el formulario, _Insert POST_ es la encargada de procesar los datos y _Result\_insert_ debe mostrar un mensaje para confirmar el estado de la solicitud. En el primer escenario, dado su alto porcentaje de error (58.00%) y su elevado tiempo de respuesta promedio (20 segundos), se puede concluir que el sistema colapsa a la hora de mostrar el formulario. EL porcentaje de error (64.50%) y el tiempo de respuesta promedio (9 segundos) de la solicitud _Insert POST_ permiten ver que no se llegan a procesar los datos. Finalmente, la solicitud _Result\_Insert_ presenta un porcentaje de error (2.50%) relativamente aceptable y un tiempo de respuesta promedio de 10 segundos, lo que se aleja de lo esperado. Por otra parte, en el segundo escenario, las solicitudes presentan 0% error y sus tiempos de respuesta se desvían ligeramente de los esperados, pero sigue siendo un resultado óptimo.

## Explicación:  
Con el análisis se puede concluir que la aplicación no responde de manera eficiente a una alta carga de usuarios de manera simulanea. Esto puede ocurrir porque no se trabaja con índices en la base de datos, los parametros ingresados pueden ser archivos muy grandes, o porque se utiliza el comando `python3 manage.py runserver`, pues está dedicado netamente al desarrollo, solo puede atender una solicitud a la vez. No refleja la escalabilidad real de la aplicación.