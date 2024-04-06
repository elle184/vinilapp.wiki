Welcome to the vinilapp wiki!


# Equipo

| Apellidos | Nombres | Rol | Correo UniAndes | Usuario Github |
|--|--|--|--|--|
| Scoth Manco | Josefa Maria | Representante de Product Owner | j.scoth@uniandes.edu.co | MariaScoth |
| Rojas Rodríguez | Natalia Paola | Desarrolladora | np.rojas1158@uniandes.edu.co | nprojas1158 |
| Becerra Arias | Adrián Francisco | Scrum Master | a.becerraa@uniandes.edu.co | elle184 |
| Ardila Cruz| Juan David | Desarrollador | jd.ardila12@uniandes.edu.co | jdardila12|

# Acuerdos y compromisos de equipo

| Regla | Categoría | Descripción |
| ----- | --------- | ----------- |
| R1    | Comunicación | Si tiene inconveniente para resolver una tarea, informar al equipo lo antes posible para dar apoyo adicional.  |
| R2    | Comunicación | Mantener una buena comunicación y hacer comentarios, opiniones, sugerencias, preguntas, entre otros, con respeto.  |
| R3    | Reuniones | Se hará reuniones o acercamientos de control para solucionar posibles bloqueos y/o terminar las actividades de equipo. Estas últimas reuniones se definirían de acuerdo con la disponibilidad del equipo.  |
| R4    | Comunicación | Los canales de comunicación para el equipo serán las herramientas Slack y WhatsApp.  |
| R5    | Reuniones |  En caso de no poder asistir a la reunión programada se debe avisar con mínimo 1 hora de anterioridad.  |

# Metodología

La metodología que vamos a seguir a lo largo del curso será la metodología ágil Scrum.  La reunión de planeación semana para la primera semana se hará el sábado, y para la semana 2 se hará el lunes en el horario de 1 a 2 de la tarde debido a las diferencias de horario con uno de los integrantes del equipo. A partir de la tercera semana las reuniones se harán a las 8 de la noche. 

Los dailys se harán los miércoles, viernes, sábado y domingo en los horarios especificados en la siguiente tabla. 

| Día | Horario |
| ----- | --------- |
| Míercoles y Viernes | 1 a 2 pm las dos primeras semanas. A partir de la tercera semana las reuniones serán a las 8:00 pm |
| Sábado y Domingo | A convenir de acuerdo con la disponibilidad del equipo y las tareas pendientes para la entrega |

Se pueden realizar reuniones extraordinarias para la solución de incidentes y/o bloqueantes, cuyos horarios se acordarán por el equipo de acuerdo con su disponibilidad. 

# Repositorios

|Nombre| Ubicación(URL/Directorio)|Propósito|
|--|--|--|
|MISW4201-202411-Frontend-Grupo25|https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo25|Repositorio Frontend |
|TheSoftwareDesignLab/BackVynils|https://github.com/TheSoftwareDesignLab/BackVynils/tree/master|Repositorio Backend|

# Ramas

|Nombre Rama| Propósito|
|--|--|
|Master| Rama principal del proyecto propuesto Vynils para subir los cambios integrados y probados |
|Develop| Rama secundaria utilizada para integrar las ramas Features y para verificar que las pruebas sean aprobadas |
|Features| Ramas independientes en las que se implementarán cada HU, es decir, a cada HU le corresponde una rama feature|
|Release1|Rama que integra las funcionalidades priorizadas para el Sprint 1 y que debe funcionar correctamente, incluído aprobación de pruebas |
|Release2|Rama que integra las funcionalidades priorizadas para el Sprint 2 y que debe funcionar correctamente, incluído aprobación de pruebas |
|Release3|Rama que integra las funcionalidades priorizadas para el Sprint 3 y que debe funcionar correctamente, incluído aprobación de pruebas |


# Flujo de Trabajo

|Acción| Quien | Cuando | Donde |
|--|--|--|--|
|Crear Rama Develop|El Equipo|En la semana 3 se genera la rama Develop desde la rama Master | Repositorio Remoto|
|Crear Ramas Features| Cada uno de los integrantes del equipo | Cada integrante crea una rama feature para la historia de usuario que se le asigne | Repositorio Remoto|
|Crear Rama Release1| El Equipo | Un integrante del equipo crea la rama Release1, en la que se integra todas las historias del sprint 1, una vez que todas las historias de usario cumplan con el criterio de DONE | Repositorio Remoto |
|Realizar tareas de desarrollo| Cada uno de los integrantes del proyecto según asignación| De acuerdo a las asignaciones y los compromisos acordados, cada persona se encarga de implementar las tareas que le corresponde de una historia de usuario| Repositorio local|
|Ejecutar pruebas|Cado uno de los integrantes del proyecto| Cada integrante se asegura de que las pruebas de la HU asignada funcionan correctamente.|Repositorio local|
|Push de rama Feature|Cada uno de los integrantes del proyecto| Cada integrante sube su rama Feature con los desarrollos realizados para una HU|Repositorio Remoto|
|Pull de rama Develop|Cada una de las integrantes del proyecto|Cada integrante hace pull a su rama local Develop para traer los cambios que hayan podido subir los demás compañeros |Repositorio Local|
|Merge de rama Develop con rama Feature|Cada uno de las integrantes del proyecto|Cada integrante hace merge de su rama Feature con la rama Develop, cuando encuentra que ésta tiene modificaciones o desea subir sus propios cambio de Feature a Develop|Repositorio Local|
|Push de rama Develop|Cada uno de las integrantes del proyecto| Cada integrante hace push de la rama Develop luego de haber realizado el Merge. | Repositorio Remoto |
|Generar rama release|El equipo en común acuerdo|Finalizada el Sprint 1 y finalizado el Sprint 2, en una reunión de equipo se verifica que todas las pruebas funcionan correctamente, se verifica estado de Jenkins y Coverage y luego se procede con la generación de un Release1 del proyecto con lo implementado del Sprint 1, y un Release2 con lo implementado en el Release2.| Repositorio Remoto |
|Reunión de equipo de trabajo | las integrantes del proyecto| Lunes :asignación de tareas, miércoles: revisión de avance y viernes: pruebas finales, resolución de Bugs, sábado: entrega de HU asignada en la semana| Repositorio Remoto|
