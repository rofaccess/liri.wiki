# Organizacion de Zenhub Board
## Estados (Pipelines o Tablero Kanban)
### Se tienen las siguientes columnas
* **Product Backlog**: Lista de tickets necesarios para culminar el producto
* **Icebox**: Lista de tickets innecesarios para entregar el TFG, Ej.: Desarrollador debe poder iniciar un ejecutable que realiza la instalación del sistema
* **Sprint Backlog**: Lista de tickets del Sprint actual
* **In Progress**: Lista de tickets en progreso
* **Review/QA**: Lista de tickets terminados que requieren pruebas de funcionamiento y revisión de código
* **Done**: Lista de tickets terminados y potencialmente desplegables.
* **Closed**: Lista de tickets ya desplegados?

### Flujos de estados
1. Un nuevo ticket inicia en el Product Backlog
2. En la reunión de planificación del Sprint se mueven algunos tickets del Product Backlog al Sprint Backlog
3. Se mueve el ticket a In Progress para comenzar a trabajar en él
4. Después de terminar el ticket se mueve a Review/QA para que otro miembro del equipo revise el trabajo realizado y proponga mejoras si es necesario. La persona que terminó el ticket debe hacer un pull request. 
5. Una vez que el ticket fue revisado, si se pacta que hay algo que cambiar antes de dar por terminado, entonces se lo mueve en el tope del Sprint Backlog. Si no hay nada que cambiar se lo mueve a Done.
6. Una vez en Done, se hace un merge del código a master.
**Obs.:** Sólo los tickets con label tarea pasan por todos los estados. Las iniciativas, epicas e historias pasan directamente a Closed una vez que los tickets contenidos en ellos pasan todos a Done.

## Épicas, historias, temas e iniciativas
### Iniciativas
Agrupan historias de usuario, por ejemplo, la primera versión funcional completa sería que el Desarrollador pueda ejecutar las pruebas en la consola y ver los resultados en la consola, esto sería una iniciativa para darle un flujo completo de valor al usuario, en la segunda versión, es decir otra iniciativa, podemos mostrar el resultado en UI en vez de terminal, en la tercera versión podemos crear un instalador del sistema, etc. . En el contexto de Github se crean como Epic, con el label Initiative.
Una iniciativa puede llevar varios sprint, inclusive se puede considerar un release. Las iniciativa nunca se agregan a un Sprint.
### Epicas
Agrupan historias de usuario complejas que tienen que estar completas para entregar valor. En el contexto de Github se crean como Epic, con el label Epic. 
Una Epica puede llevar varios Sprint a medida que se va iterando y refinando. Los Epic nunca se agregan a un Sprint.
### Historias
Provee la descripción de un requisito de usuario, en teoría por si mismo debe aportar valor, pero si está dentro de una épica consideraremos que todo lo que está dentro de la epica debe terminar para que el valor de la historia sirva. En el contexto de Github se crean como Epic, con el label History
En teoría una historia debe tener un tamaño suficiente para poder ser terminado en un sprint, pero en los inicios del proyecto vamos a ignorar esa ñembo regla porque el aportar un valor completo inicial al usuario puede llevar más de un sprint. Al inicio las Historias no se agregan a un Sprint pero cuando podamos granularizarlos más deberían ser terminables dentro de un sprint y ser agregados dentro de un Sprint.
### Tareas
Son tareas especificas que hacer para terminar con una historia de usuario. En el contexto de Github se crean como Issue, con el label Task. Las tareas siempre se agregan a un sprint y debe poder culminarse dentro de un sprint.
### Temas
Son agrupaciones de temas comunes, como ser bug, performance, refinement_level_cero, refinement_level_low, etc. los temas son representados con labels.

## Labels
* Initiative: Para indicar que un ticket es una iniciativa
* Epic: para indicar que un ticket es un Epic
* History: para indicar que un ticket es una historia
* Task: para inicar que un ticket es una tarea
* bug: para indicar que el ticket corresponde a un bug
* refinement_level_zero: para indicar que una iniciativa, epic, tarea o historia no tiene descripción
* refinement_level_low: para indicar que que una iniciativa, epic, tarea o historia el ticket tiene una descripción burda
* refinement_level_medium: para indicar que que una iniciativa, epic, tarea o historia ya tiene una descripción clara. Estos tickets son candidatos para un planning.
* refinement_level_high: para indicar que una historia de usuario tiene descripción y tareas, o que una tarea ya tiene pasos claros. 

**Bibliografía**
* https://es.atlassian.com/agile/project-management/epics-stories-themes
* http://diegoacosta.net/blog/2017/12/10/scrum-con-jira-relacion-entre-epicas-historias-y-tareas-tecnicas/