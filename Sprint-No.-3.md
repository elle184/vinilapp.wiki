## Cubrimiento de Funcionalidades

|Historias de Usuario|
| ------- |
|HU16 - Menú principal| 
|HU17 - Menú de opciones|
|HU01 - Consultar catálogo de álbumes|
|HU02 - Consultar la información detallada de un álbum |
|HU03 - Consultar la información detallada de un artista|
|HU04 - Consultar el listado de artistas|
|HU05 - Consultar listado de coleccionistas|
|HU06 - Consultar la información detallada de un coleccionista|
|HU07 - Crear un álbum|
|HU13 - Crear premios|


*Nota: inicialmente se había seleccionado implementar la HU08 en lugar de la HU13, ya que como se tenía una deuda desde la primera semana era posible por velocidad y similitud con la HU07, implementar la HU13.

## Diseño GUI

Se realizaron modificaciones en la interfaz para las historias de usuario definidas en el punto anterior. Para ver en detalle estas modificionaes, ver el enlace de 
[Figma](https://www.figma.com/file/qcthDM1hSWQ2BSOiGJb0xm/VinilApp?type=design&node-id=0%3A1&mode=design&t=nSPfnhzcOKZRgMNI-1)

## Estrategia de Pruebas
[Estrategía de Pruebas](https://uniandes-my.sharepoint.com/:w:/r/personal/a_becerraa_uniandes_edu_co/Documents/Semestre%202/Ingenier%C3%ADa%20de%20software%20para%20aplicaciones%20m%C3%B3viles/Semana%203/[Estrategia_de_pruebas_Sprint2.docx](https://uniandes-my.sharepoint.com/:w:/r/personal/a_becerraa_uniandes_edu_co/Documents/Semestre%202/Ingenier%C3%ADa%20de%20software%20para%20aplicaciones%20m%C3%B3viles/Semana%203/Estrategia_de_pruebas_Sprint2.docx?d=wfba343f6929c44278d2d4a606745878c&csf=1&web=1&e=9FanH2)?d=wfba343f6929c44278d2d4a606745878c&csf=1&web=1&e=9FanH2)



## Diseño Arquitectónico

### Diagrama de Clases

![class-diagram(2)](https://github.com/elle184/vinilapp/assets/129342513/ac01616b-f587-4b15-a223-52a3730b1b20)



### Diagrama de Paquetes

![ModeloPaquetes drawio(2)](https://github.com/elle184/vinilapp/assets/129342513/b7756c01-58b9-4171-8772-eb80d1a22bed)



### Diagrama de Componentes


![Componentes3](https://github.com/elle184/vinilapp/assets/129342513/b5f98780-0cbe-4b0e-a0c5-5ac303497f0b)





## Microoptimizaciones

Se identifica que en la rama develop se encuentran algunos archivos anteriores en las carpetas layout y nav que posiblemente se hayan agregado de las otras ramas. 

![image](https://github.com/elle184/vinilapp/assets/129342513/e88c02f6-f1ec-448d-8e6e-b0f2935e38c9)


Estos archivos se borran puesto que no se usan en la app, quedando las carpetas de la siguiente manera:

![image](https://github.com/elle184/vinilapp/assets/129342513/8e709ea6-7bdf-4f0c-af8d-429819caf490)

Al ejecutar la herramienta de Inspección de Código de Android Studio obtenemos el siguiente resultado:

![image](https://github.com/elle184/vinilapp/assets/129342513/97a3285a-c400-4537-88f3-cd2a84004a87)

Para Android se tiene un error de referencia inexistente:

![image](https://github.com/elle184/vinilapp/assets/129342513/31da6ca7-dfcb-404b-81e7-ad60881ec9c3)

Se corrigen algunos errores de texto basura como el siguiente: 

![image](https://github.com/elle184/vinilapp/assets/129342513/ce2e6866-c9f2-4d1c-b89c-4da5666d4c46)

Luego de aplicar algunas correcciones, se obtiene el siguiente resultado, el cual indica que aún permanecen algunas falencias. Por el momento se opta por dejarlas allí ya que algunas conciernen a las versiones de las librerías, tema del que no se tiene el conocimiento completo para solucionarlo. Sobre las correcciones de internacionalización, a pesar de que se habló en el curso sobre el tema, no hace parte de los requisitos solicitados para el Sprint 3.

![image](https://github.com/elle184/vinilapp/assets/129342513/bcf4eae5-91a8-4921-836c-534525f92466)





## Reporte del Perfilamiento de la App
Desde el celular con versión de Android 11
![image](https://github.com/elle184/vinilapp/assets/142239999/3fbccfa4-b127-41a4-9548-49e14460d5fa)
![image](https://github.com/elle184/vinilapp/assets/142239999/e36fb71c-d75b-4ef8-94b1-d101212952ba)
![image](https://github.com/elle184/vinilapp/assets/142239999/797df480-fad8-4942-bcf5-6ce4a8963075)
![image](https://github.com/elle184/vinilapp/assets/142239999/8458f8dc-267c-4e2a-bb72-f6a12a4a9e65)
![image](https://github.com/elle184/vinilapp/assets/142239999/243acd02-fb9b-474d-a915-efd101959239)
![image](https://github.com/elle184/vinilapp/assets/142239999/18f212c7-6996-40a9-b184-4cb1b17f8683)
![image](https://github.com/elle184/vinilapp/assets/142239999/71b44228-8032-4bbf-86c7-118da6c7b4b0)
![image](https://github.com/elle184/vinilapp/assets/142239999/25edd875-7ebd-489f-a934-f15cf7856b9f)
![image](https://github.com/elle184/vinilapp/assets/142239999/9e30594a-0823-40aa-aa61-4422214195fe)

Perfilamiento desde Emulador 29

![image](https://github.com/elle184/vinilapp/assets/142239999/63a21850-96d2-4322-9eea-8c1df155acde)
![image](https://github.com/elle184/vinilapp/assets/142239999/adde9931-e782-40dd-99f7-19a4fdbe771e)

Desde Emulador Pixel 3a API 29

Cada pico representa una interacción con los botones
![image](https://github.com/elle184/vinilapp/assets/129342513/e9c278f7-7673-418e-aa04-7d6431528712)
![image](https://github.com/elle184/vinilapp/assets/129342513/bd9e319d-8615-4511-91da-13636e201710)

De las imágenes anteriores podemos observar que la aplicación puede llegar a hacer casi el 50% del consumo de la CPU, mientras la memoria se mantiene casi que constante en toda la ejecución, y no llega a consumir el 50% del total de la memoria.
Se observa también bastante variación en el rendimiento de la aplicación en cada caso, puesto que en el primero parece que el consumo de memoria es mayor y esto justificaría que se requieren implementar técnicas para manejo de memoria de forma eficiente. El segundo caso pareciera indicar que la aplicación no consume mucha memoria y el uso de cpu es bajo. El tercer caso en cambio indica que el uso de cpu es mayor y que se requiere optimizar. Habría que realizar más perfilamiento para detectar un comportamiento más acertado de la aplicación y aplicar mecanismos de optimización para que la aplicación sea más eficiente en cuanto al uso de recursos del dispositivo.






## Buenas prácticas

Para evitar los ANRs se incluyó el manejo de error al solicitar información al API, de tal manera que la aplicación no se bloqueara sino que si algo fallaba mostrara un mensaje de error en la pantalla y terminara el proceso.  
Para mejorar la accesibilidad se hicieron cambios sencillos pero significativos para el uso de la aplicación. Entre ellos tenemos que para las imágenes se añadió una descripción, se modificó el tamaño de los elementos para que cumplieran con mínimo 48dp, se modificaron algunos colores de letra que eran muy claros y para los campos de ingreso de información se indicó que tipo de información se debía ingresar. 


## Accesibilidad

Sobre la revisión realizada en la aplicación ver el documento de Estrategia de Pruebas, en donde se incluyó el reporte.
https://uniandes-my.sharepoint.com/:w:/r/personal/a_becerraa_uniandes_edu_co/Documents/Semestre%202/Ingenier%C3%ADa%20de%20software%20para%20aplicaciones%20m%C3%B3viles/Semana%203/[Estrategia_de_pruebas_Sprint2.docx](https://uniandes-my.sharepoint.com/:w:/r/personal/a_becerraa_uniandes_edu_co/Documents/Semestre%202/Ingenier%C3%ADa%20de%20software%20para%20aplicaciones%20m%C3%B3viles/Semana%203/Estrategia_de_pruebas_Sprint2.docx?d=wfba343f6929c44278d2d4a606745878c&csf=1&web=1&e=9FanH2)?d=wfba343f6929c44278d2d4a606745878c&csf=1&web=1&e=9FanH2
