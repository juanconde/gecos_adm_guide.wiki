Cuando se empieza a evaluar o implantar GECOS, merece la pena detenerse
a planificar el modelado que se va a hacer de la organización; hay pocos
pasos que no sean reversibles, pero los cambios a posteriori pueden ser
costosos. Para cualquier organización que tenga más de una sede hay que
considerar si se va a modelar como un solo dominio o como varios. Cada
opción tiene sus pros y sus contras, los principales son los que siguen:

* Un solo dominio 
** Pros: 
*** Pueden imponerse desde un solo punto políticas que afecten a toda la organización 
*** Pueden moverse objetos desde cualquier punto a cualquier otro dentro de toda la organización 
** Contras: 
*** No puede haber objetos con el mismo nombre en dos lugares de la organización (p.ej. No puede haber dos OU que se llamen “Aula”)
*** Si hay varios AD puede ser necesario hacer modificaciones para eliminar nombres de máquina o de usuario duplicados. 
*** Si hay varios administradores, deberán obedecer desde el principio un mismo esquema de nomenclatura. 

* Varios dominios: 
** Pros: 
*** Pueden aplicarse las mismas denominaciones, tantas veces como dominios 
*** Los administradores de un dominio no van a interferir con los de otro. Las necesidades de coordinación son menores. 
*** Ante posibles reordenaciones de la organización, la fragmentación es más sencilla. 
*** Si hay más de un AD, no hay que preocuparse por duplicidades de nombres 
** Contras: 
*** No pueden aplicarse políticas globales (aunque pueden replicarse sin demasiado esfuerzo en los diferentes
dominios). 
*** Mayor riesgo de divergencia en la gestión. 
*** No es posible mover, sin intervenciones manuales, objetos de un dominio a otro. 
*** Las eventuales unificaciones en la organización dejan dominios "históricos" sin sentido actual.

h3. 4.1 [[Algunas prácticas convenientes]]

h3. 4.2 [[Instalación de un puesto]]

h3. 4.3 [[Haciendo pruebas]]


