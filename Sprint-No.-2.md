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

## Reflexión Estimación Sprint 2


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