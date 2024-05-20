## Cubrimiento de Funcionalidades

|Historias de Usuario|
| ------- |
|HU16 - Menú principal| 
|HU17 - Menú de opciones|
|HU01 - Consultar catálogo de álbumes|
|HU03 - Consultar la información detallada de un artista|
|HU04 - Consultar el listado de artistas|
|HU05 - Consultar listado de coleccionistas|
|HU06 - Consultar la información detallada de un coleccionista|

## Diseño GUI

Se realizaron modificaciones en la interfaz para las historias de usuario definidas en el punto anterior. Para ver en detalle estas modificionaes, ver el enlace de 
[Figma](https://www.figma.com/file/qcthDM1hSWQ2BSOiGJb0xm/VinilApp?type=design&node-id=0%3A1&mode=design&t=nSPfnhzcOKZRgMNI-1)

## Estrategia de Pruebas

[Estrategia_de_pruebas-4-2.pdf](https://github.com/elle184/vinilapp/files/15289215/Estrategia_de_pruebas-4-2.pdf)

## Diseño Arquitectónico

### Diagrama de Clases

![class-diagram(1)](https://github.com/elle184/vinilapp/assets/129342513/5d4f1c30-6f26-4de4-9547-c9b3a084c653)


### Diagrama de Paquetes

![ModeloPaquetes drawio(2)](https://github.com/elle184/vinilapp/assets/129342513/b7756c01-58b9-4171-8772-eb80d1a22bed)



### Diagrama de Componentes


![Componentes2 drawio(1)](https://github.com/elle184/vinilapp/assets/129342513/0961ef29-5205-499e-a1ee-f412eaf10462)





## Microoptimizaciones

Ejecutando la herramienta Inspect Code, encontramos las siguientes oportunidades de mejora en la aplicación:

![image(11)](https://github.com/elle184/vinilapp/assets/129342513/b9084a3d-3b1d-4188-8393-8ab79de234ba)
Se vuelve a ejecutar Inspect Code y se evidencia el siguiente resultado

![image](https://github.com/elle184/vinilapp/assets/142239999/d2276fb5-4aca-4340-a049-c6be3ddf9748)



Se evidencia a continuación las correcciones realizadas en el código:

|Código original|Código corregido|
|------|------|
|![image](https://github.com/elle184/vinilapp/assets/129342513/c096172e-aef3-4094-8cac-0c83a1a838f6)|![image(12)](https://github.com/elle184/vinilapp/assets/129342513/0bc73fbf-801b-4877-a22b-c2cdd6c05906)|

Algunas correcciones adicionales que se realizan son: 
1. Borrar los activities que se generan al crearlos como activities vacíos y que nunca se van a utilizar en la aplicación.
2. Identificamos que teníamos replicado las clases del modelo y mantuvimos solamente las que correspondían al paquete data en model.
3. Eliminar los paquetes vacíos y ordenar los elementos para que cumplan con el MVVM. 


## Reporte del Perfilamiento de la App

Ejecutando la aplicación en un celular con versión Android 11, obtenemos el siguiente rendimiento de la aplicación:

Se hace clic en el botón Coleccionista, es decir, el primer botón de izquierda a derecha, para acceder al menú

![image(15)](https://github.com/elle184/vinilapp/assets/129342513/eed56784-5eb8-4c7c-b87b-69e0d6adf906)

Se hace clic en Álbumes para obtener la lista

![image(16)](https://github.com/elle184/vinilapp/assets/129342513/53744d6b-e57d-4d1a-b4cb-fab4acb0174c)

Se hace clic en Artistas para obtener la lista

![image(13)](https://github.com/elle184/vinilapp/assets/129342513/0863c721-0166-41c7-924f-2f8f6857c30d)

Se hace clic en Coleccionistas para obtener la lista

![image(14)](https://github.com/elle184/vinilapp/assets/129342513/a1d11bbd-1c1f-426e-9797-531fbbfae450)

## Reflexión del Sprint 2


Horas estimadas: 3 horas por persona

Horas dedicadas: 25.7 horas en total por semana

Motivo de desviación: Ajustes basados en conocimiento adquirido del Sprint 1

En el Sprint 2, se aplicaron los aprendizajes del Sprint 1, lo que resultó en una estimación más precisa de las horas necesarias para completar cada historia de usuario. A pesar de los ajustes, el total de horas dedicadas fue de 25.7 horas, lo cual indica una mejor planificación y distribución del trabajo en comparación con el Sprint 1.

Durante el Sprint 2, el equipo se centró en implementar y mejorar varias funcionalidades clave de la aplicación, como el menú principal, las opciones de menú, la consulta de catálogos de álbumes y la información detallada de artistas y coleccionistas. A continuación, se presenta una reflexión detallada basada en las actividades y hallazgos de este sprint:

*Microoptimizaciones*
Ejecutando la herramienta Inspect Code, se encontraron diversas oportunidades de mejora en la aplicación. Estas mejoras contribuyeron significativamente a la optimización y mantenimiento del código. Las acciones tomadas incluyen:

*Eliminación de Activities Vacíos:* Se identificaron y eliminaron activities que se habían creado pero nunca se utilizarían en la aplicación.
Reducción de Clases Duplicadas: Se detectó la duplicación de clases del modelo. Las clases se consolidaron para mantener únicamente aquellas que correspondían al paquete data en model.

*Reorganización de Paquetes:* Se eliminaron paquetes vacíos y se reorganizaron los elementos para cumplir con el patrón arquitectónico MVVM (Model-View-ViewModel).
Estas microoptimizaciones no solo mejoraron la calidad del código, sino que también facilitaron el mantenimiento y la escalabilidad de la aplicación.

*Reporte del Perfilamiento de la App*
El rendimiento de la aplicación se evaluó ejecutándola en un dispositivo con Android 11. A continuación, se detalla el rendimiento observado:

*Acceso al Menú de Coleccionistas:* Al hacer clic en el botón Coleccionista (el primer botón de izquierda a derecha), se accede al menú correspondiente.

*Acceso a la Lista de Álbumes:* Al hacer clic en Álbumes, se obtiene la lista correspondiente.

*Acceso a la Lista de Artistas:* Al hacer clic en Artistas, se obtiene la lista correspondiente.

*Acceso a la Lista de Coleccionistas:* Al hacer clic en Coleccionistas, se obtiene la lista correspondiente.

*Conclusión*
El Sprint 2 fue productivo y trajo consigo varias mejoras tanto en términos de funcionalidad como en la calidad del código. La realización de microoptimizaciones y la reestructuración del código ayudaron a mejorar la eficiencia y el rendimiento de la aplicación. Además, el perfilamiento de la aplicación permitió identificar y solucionar posibles cuellos de botella en el rendimiento.

Para futuros sprints, es importante continuar con la práctica de perfilamiento regular y la optimización del código para asegurar un rendimiento óptimo y una experiencia de usuario fluida. La experiencia adquirida en este sprint será invaluable para mejorar aún más la planificación, estimación y ejecución de tareas en los próximos sprints.

## Gráfica de Velocidad Sprint 2
![Untitled diagram-2024-05-20-021743](https://github.com/elle184/vinilapp/assets/142359247/a6c156b5-9c09-4c76-aa19-9a8a9ce5a780)



## Retrospectiva

<img width="1501" alt="Screenshot 2024-05-19 at 9 09 34 PM" src="https://github.com/elle184/vinilapp/assets/2080035/67b4ca99-2668-4251-b5f1-eaf724e733a3">

### Planes de acción y compromisos

#### Depender de otros para hacer el trabajo

1. Mejorar la autogestión de manera personal.
2. Mantener comunicación abierta en caso de que existan dependencias (Pair programming).
3. Tener claras las dudas para resolverlas con el par o con el product owner.
4. Buscar mas puntos de apoyo para resolver las actividades lo más independiente posible.

#### Los errores en la comunicación

1. Estar pendientes de los canales de comunicación.
2. Comprometerse a que no pase de 2 días la retroalimentación en los canales de comunicación.

#### Más compromiso al momento de las entregas

1. Tener una lista de actividades a realizar.
2. Definir un calendario de entregas de las actividades.

#### Iniciativa para realizar las actividades de la semana

1. Tomar la actividad pendiente siempre y cuando el integrante del equipo tenga espacio en su agenda de compromisos.

#### Participar y proponer en la reuniones

1. Realizar una lluvia de ideas.
2. Establecer un orden del día.

#### Informar al equipo en caso de problemas, con tiempo

1. En caso de no cumplir con el calendario de entregas, hablar con el grupo y/o definir una sesión para describir el problema y hallar la solución en equipo.

#### Estar atentos en ayudar los días de entrega

1. Establecer una reunión de seguimiento a mitad de semana para conocer los avances del equipo.