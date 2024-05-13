Sprint 2...

## Burndown chart del sprint 1
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142316821/e9dc6bc6-f246-4e52-9657-e1fb0e82b1ec)


## Historias de usuario de la iteración

| Identificador  | Nombre   | Descripción   | Sprint | Puntos de Historia |
|---|---|---|---|---|
| [HU002](H002) | Consultar la información detallada de un álbum | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él | 2 | 3 |
| [HU004](H004) | Consultar la información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él | 2 | 2 |
| [HU005](H005) | Consultar listado de coleccionistas | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese | 2 | 2 |

## Reuniones del equipo
[Reunión equipo semana 5](https://www.youtube.com/watch?v=r8w8ixMoZRo)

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

Tipo | Nivel | Técnica | Objetivo
-- | -- | -- | --
No funcional | Sistema | Perfilamiento | Hacer pruebas de perfilamiento manuales en los siguientes escenarios: Paso de background a foreground Interacción, Reposo, retoma de interacción Varias apps abiertas en el dispositivo
Funcionales | Integración | Pruebas e2e | Correr pruebas automatizadas sobre la interfaz gráfica que ejecuten las acciones sobre la app móvil en diferentes dispositivos Android. Los dispositivos son con API version 21, 22 y 34. Las pruebas se enfocan en los criterios de aceptación de las historias de usuario.
Funcionales | Sistema | Pruebas manuales | Pruebas manuales atendiendo el inventario de pruebas propuesto.



### Inventario de pruebas manuales 
Las pruebas manuales del sprint empiezan en la PM8

[Inventario de pruebas manuales](https://1drv.ms/x/s!AvATt75FC1OqsBNQvYER0l2-8R54?e=gjBTxk)


### Pruebas E2E

[Video](https://www.youtube.com/watch?v=x-p0dMHzcfM)
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/31115265/9ef3919d-733b-4eb7-a3cc-96cc3f22ed97)


### Perfilamiento

#### Samsung S21 API 34 

##### Arranque 
 
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/31115265/d3b71c8d-f9f2-457e-8773-c7e630d54e60)

##### Paso de Background a foreground.

![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/31115265/d9a54a92-7698-4822-9e29-bcef4e44919a)

La memoria baja a 150Mb estando en background y sube a 183Mb estando visible. Esto refleja que le consumo de memoria de la aplicación en runtime es relativamente bajo. También podemos notar que el uso de CPU es bajo o nulo durante la transición, todo lo que aumenta es la RAM.

##### Reposo-Interacción-Reposo 
 
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/31115265/baea4a80-a510-41e0-b04f-2c1b591ee380)

En este caso se ve como la aplicación mantiene un consumo estable de memoria que, de hecho, baja de 183Mb a 170Mb. 

Todos estos casos fueron medidos con varias aplicaciones abiertas en simultáneo. 

En general el uso de CPU y Memoria se mantiene bajo y estable (<30% y <200Mb), los picos suceden cuando se hace el primer llamado al backend o cuando se pasa de background a foreground. Cosas que son esperadas. Además, vemos que el uso de meoria va bajando con el transcurso del tiempo y creemos que se trata de el garbage collector de Android, trabajando de manera esperada.  


### APK sprint 2

[APK vinilos sprint 2](https://drive.google.com/file/d/1LxcsctxUqWNw40hshO1oC7xzTLTlDT1A/view?usp=drive_link)