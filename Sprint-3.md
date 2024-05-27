## Burndown chart del sprint 2
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142316821/498c3fa3-ee6a-4d9a-8a9d-78c5960e8c36)

### Resumen del Burndown Chart del Sprint 2

El Burndown Chart muestra el progreso de la iteración (en azul) y del proyecto (en naranja) durante el sprint 2.

#### Puntos Clave:
Inicio del Sprint:

El proyecto comenzó con 18 puntos de historia pendientes.

La iteración comenzó con 7 puntos de historia pendientes.

Progreso de la Iteración (línea azul):

En la tercera semana del proyecto (primera de la iteracion), los puntos de historia se mantuvieron en 7.
En la cuarta semana del proyecto (segunda de la iteracion),  los puntos de historia se redujeron a 0, completando todas las tareas asignadas a la iteración.

Conclusión:

El equipo logró completar todas las tareas de la iteración a tiempo, reduciendo los puntos de historia de 7 a 0 en la cuarta semana. Sin embargo, el progreso del proyecto se concentro en la cuarta semana. Esto indica que aunque la iteración fue exitosa, el trabajo presento una concentracion de trabajo mayor hacia el final del sprint y esto podria ser una opcion de mejora por ejemplo ajustando la planeacion.



## Historias de usuario de la iteración

| Identificador  | Nombre   | Descripción   | Sprint | Puntos de Historia |
|---|---|---|---|---|
| [HU006](H006) | Consultar la información detallada de coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales | 3 | 2 |
| [HU007](H007) | Crear un álbum | Como coleccionista quiero agregar un álbum al listado para mantener la lista actualizada | 3 | 2 |
| [HU008](H008) | Asociar tracks con un album | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo | 3 | 2 |

## Reuniones del equipo
[Reunión equipo semana 7](/ramirez-alejo/MISO-AppMoviles-Vinilos/wiki/Reunión-W7)

[Reunión equipo semana 8](/ramirez-alejo/MISO-AppMoviles-Vinilos/wiki/Reunion-W8)

## Diseño de arquitectura del sistema
### Diagrama de contexto
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142316821/745505a7-bd21-46a3-b6c6-c4fd81472935)
### Diagrama de clases
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142316821/ee77e703-eac6-4502-badc-51de8e37f64f)
### Diagrama de paquetes
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142316821/7a033c48-647f-4251-9daa-9acbf2619698)
### Diagrama de componentes
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142316821/632761aa-dba2-4bbe-8425-4ad7b3fb84ff)


## Estrategia de pruebas

[Estrategia de pruebas para el sprint 3](https://1drv.ms/w/s!AvATt75FC1OqsBnQkBilNiHq7QkD?e=Us1Us4)



### Inventario de pruebas manuales 
Las pruebas manuales del sprint empiezan en la PM8

[Inventario de pruebas manuales](https://1drv.ms/x/s!AvATt75FC1OqsBNQvYER0l2-8R54?e=gjBTxk)


### Pruebas E2E

[Video](https://www.youtube.com/watch?v=1NsWIMgXcmM)

![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/31115265/9f53e504-6380-42d7-bad7-1f772d2435a4)


### Pruebas de reconocimiento 

Las pruebas de reconocimiento son fundamentales en el desarrollo de aplicaciones móviles, ya que permiten evaluar cómo se comporta la aplicación en situaciones aleatorias y no planificadas. Utilizando herramientas como Monkey de Android y Firebase Test Lab Robo, se pueden generar eventos aleatorios que simulan la interacción del usuario, ayudando a identificar posibles fallos y comportamientos inesperados. Estas pruebas no solo garantizan la robustez y la estabilidad de la aplicación, sino que también mejoran la experiencia del usuario final al asegurar que la aplicación funcione correctamente en una amplia gama de escenarios.

#### Aleatorias Monkey ADB

A continuación, presentaremos un video que muestra la ejecución de una sesión de pruebas de reconocimiento utilizando Monkey, acompañado por el log de ejecución correspondiente. Este material evidencia cómo la herramienta inyecta eventos aleatorios y cómo la aplicación responde a estos, proporcionando una visión clara de su rendimiento y estabilidad bajo condiciones impredecibles.

- [Log de ejecución Monkey ADB](https://drive.google.com/file/d/16ZF-PTaJ_akA1SDwN_ZE-WXtUEq5opQL/view?usp=drive_link)
- [Video ejecución Monkey ADB](https://drive.google.com/file/d/11q-kV-CTGzvMcvqK_-8Tgw_ME-axdlso/view?usp=drive_link)

<img src="https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142703349/22517fca-49a2-44ad-b119-d626afae2ca5" width=60% height=60%>

#### Firebase TestLab Robo

Creamos un escenario de prueba en Firebase test lab en un dispositivo Pixel 5 con nivel de API 30. Se ejecuto una prueba de reconocimiento de 5 minutos, a continuación, se muestra el video de la ejecución y se adjunta el grafico de rastreo:

![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142703349/ddcdfb1d-6fd8-43db-a255-e22bf7b93364)


- [Video ejecución Firebase test lab](https://drive.google.com/file/d/1fSkjYhd2b4SZrktiwLQW9vyDTZvf3h1G/view?usp=drive_link)
- [Grafico de rastreo](https://drive.google.com/file/d/1zg4xTUJZjIKSbxs4J4V9kvBtr-vkiXuD/view?usp=sharing)

<img src="https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142703349/e1188929-efcf-480b-8c19-80417cabbf58)" width=30% height=30%>




### Perfilamiento

#### Samsung S21 API 34 

##### Arranque 

También hay un incremento en la memoria de la aplicación durante su uso (pero no se detectan memory leaks). El incremento se explica porque se navega a distintas secciones de la aplicación.

![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/31115265/6044b3dc-21b9-40ba-baab-937cfb9e8b74)

##### Paso de Background a foreground.


###### Background 

![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/31115265/77ff5373-a999-4613-a662-317d69826669)

###### Foreground

![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/31115265/d9a54a92-7698-4822-9e29-bcef4e44919a)

La memoria baja a 123MiB estando en background y sube a 157Mb estando visible. Esto refleja que le consumo de memoria de la aplicación en runtime es relativamente bajo. También podemos notar que el uso de CPU es bajo o nulo durante la transición, todo lo que aumenta es la RAM.

##### Reposo-Interacción-Reposo 

###### Reposo 
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/31115265/f17cef89-69a2-4d9f-8f8c-f192a04f1475)

###### Interacción
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/31115265/fcbf9f4b-9a99-40a0-88a7-32b449e635ff)

###### Reposo
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/31115265/79282889-62fe-4f0e-a24d-65ae66008847)

###### Apagado de pantalla
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/31115265/52cd68ed-09a7-48e3-9271-e97d30d93ea3)

En este caso se ve como la aplicación mantiene un consumo estable de memoria que no incrementa. Los incrementos de memoria y el uso del CPU suceden cuando se hacen llamados al backend o al cache de la aplicación.

Todos estos casos fueron medidos con varias aplicaciones abiertas en simultáneo. 

En general el uso de CPU y Memoria se mantiene bajo y estable (<30% y ~=200Mb).

Los picos de uso de memoria y CPU están cuando se hacen llamados al backend 



### Accesibilidad 

Para mejorar la accesibilidad de la aplicación, utilizamos la herramienta Accessibility Scanner. Esta herramienta generó un reporte detallado con recomendaciones específicas para optimizar la accesibilidad de nuestra aplicación. Basándonos en los resultados obtenidos, implementamos las mejoras sugeridas, lo que permitió una experiencia más inclusiva y accesible para todos los usuarios.

Realizar análisis de accesibilidad es esencial para asegurar que nuestra aplicación sea fácil de usar para todos, independientemente de sus capacidades o circunstancias. Esto no solo beneficia a personas con discapacidades, sino también a aquellos que puedan estar en situaciones temporales de limitación, como usuarios en entornos ruidosos o con pantallas pequeñas. Además, al mejorar la accesibilidad, incrementamos la satisfacción del usuario y ampliamos nuestro alcance, cumpliendo con estándares de calidad y fomentando una experiencia inclusiva para todos.

A continuación, presentamos las evidencias y resultados detallados del reporte generado por Accessibility Scanner. Estas evidencias destacan las áreas específicas que mejoramos y muestran cómo cada ajuste contribuyó a una mejor accesibilidad general de nuestra aplicación.

#### Evidencias reporte accesibilidad

- [Video reporte](https://drive.google.com/file/d/1aX0Wy_4OIr7BuI1zzVKsiupNA69frLLS/view?usp=sharing)
- [Archivos reporte](https://drive.google.com/file/d/1MmWEbaRsxvYRg0HEU1_ZuQebjlF8DzHr/view?usp=sharing)

<img src="https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142703349/a7c64668-dc4d-45e2-ba0f-8dda6beb5fc9" width=30% height=30%>


#### Implementación de las mejoras en la aplicación 

[Pull request  accesibilidad](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/pull/81)


###  Micro-optimizaciones

En nuestro enfoque de micro optimización, hemos adoptado el uso de estructuras y tipos que son eficientes en términos de memoria. Utilizamos Sealed Classes para gestionar estados de manera optimizada, Data Classes para representar datos de forma inmutable y Lazy Composables para cargar elementos de manera eficiente en la interfaz de usuario. Estas decisiones no solo mejoran el rendimiento general de la aplicación, sino que también optimizan el uso de memoria al reducir la cantidad de recursos necesarios para mantener y procesar datos.


#### data class

![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142703349/f57c0fe6-bb3d-41e3-87ef-49d2dbb268c5)
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142703349/cab8d05b-b129-4aa1-8067-57a368d02b24)
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142703349/7f00c4ba-49a7-4581-a913-dce847909098)

#### sealed class
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142703349/77be671d-1207-4119-bb14-c65f89b06be0)

#### Lazy Composables
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142703349/04bbc4d6-1049-4cb3-9386-b53a4a888853)
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142703349/2ee0cde4-a126-463c-bb93-ce0267a2bf5b)


 


### APK sprint 3

[APK vinilos sprint 3](https://drive.google.com/file/d/1Pdovqbb4d9PXRPepI9Hmq3nWhYBRnWEh/view?usp=sharing)
