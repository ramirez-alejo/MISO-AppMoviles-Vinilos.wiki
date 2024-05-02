


## Historias de usuario

| Identificador  | Nombre   | Descripción   | Sprint | Puntos de Historia |
|---|---|---|---|---|
| [HU001](H001) | Consultar catálogo de álbumes | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan | 1 | 3 |
| [HU003](H003) | Consultar el listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesan | 1 | 2 |

## Reuniones de equipo
[Video de la reunión semana 3](https://www.youtube.com/watch?v=_fNXY74928k)

## Diseño de arquitectura del sistema
### Diagrama de contexto
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142316821/745505a7-bd21-46a3-b6c6-c4fd81472935)
### Diagrama de clases
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142316821/ee77e703-eac6-4502-badc-51de8e37f64f)
### Diagrama de paquetes
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142316821/2213a22f-8dfa-4a01-9f85-28d331b1539b)
### Diagrama de componentes
![image](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142316821/b7be952c-df7e-418e-8a1f-b98bf345a6c0)

## Estrategia de pruebas
[estrategia de pruebas Vinyls.pdf](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/files/15055536/estrategia.de.pruebas.Vinyls.pdf)

## Resultados estrategia de pruebas

Video: [https://www.youtube.com/watch?v=F0egdqZX--s](https://www.youtube.com/watch?v=F0egdqZX--s)

### Implementación 

Para la estrategia de pruebas de ambas historias se implementó lo siguiente: 
1. Pruebas manuales 
 
2. Pruebas E2E 
Las pruebas E2E se ejecutaron de dos modalidades, unas creando la actividad desde 0 y otras utilizando un servicio fake para utilizar datos mock. Además se ejecutaron en tres dispositivos que tienen las versiones 21, 22 y 34 del API de Android. 
Ambas estrategias se encuentran en la ruta `app.src.androidTest.java.com.examples.viniloscompose.*` 
Las pruebas que ejecutan la aplicación desde 0 se encuentran en la carpeta **activityTests**. Dentro de estas hay unas pruebas generales que prueban el correcto funcionamiento de la navegación (_NavigationTest.kt_) y la pantalla de inicio (_InicioScreenTest.kt_). 
Las pruebas que ejecutan las pantallas con datos mock se encuentran en la carpeta **composeTests**. 

#### HU001 
1. Pruebas manuales 
 
2. Pruebas E2E 
   - activityTests:  
     - (AlbumScreenTest.kt) Se valida el correcto renderizado de la página de listar Álbumes incluyendo su contenido. Esto sólo se hace un test llamado renderAlbumTestScreen. 
   - composeTests: 
     - (AlbumScreenTest.kt) En 2 tests se valida lo siguiente que hace parte de los criterios de aceptación. 
         1. La página renderiza la cantidad esperada de Álbumes (3). 
         2. Los álbumes tienen lo que se espera de ellos: Nombre, Imágen, Nombre del artista. 
 
 
#### HU003 
1. Pruebas manuales 
 
2. Pruebas E2E 
   - activityTests:  
      - (MusicianScreenTest.kt) Se valida el correcto renderizado de la página de listar Álbumes incluyendo su contenido. Esto sólo se hace un test llamado renderMusicianTestScreen. El test tiene en cuenta la navegación a la página y el renderizado de los componentes que hacen parte de la página.  
   - composeTests: 
     - (MusicianScreenTest.kt)  En 2 tests se valida lo siguiente que hace parte de los criterios de aceptación. 
        1. La página renderiza la cantidad esperada de Artistas (3). 
        2. Los artistas tienen lo que se espera de ellos: Nombre e Imágen. 

 

### Inventario de pruebas manuales
[Inventario-pruebas-manuales.xlsx](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/files/15143249/Inventario-pruebas-manuales.xlsx)

### APK

[APK-vinilos](https://drive.google.com/file/d/1LQ576A_pfC64xrb9sUgMTngV1a09kQ5N/view?usp=drive_link)

#### Aplicación instalada con el apk  ejecutándose en un dispositivo físico

<img src="https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/assets/142703349/a71ee19b-2e06-4bb6-83a0-7c2e5c3dea78" width=30% height=30%>

# Retrospectiva
[Retrospectiva iteración 1](https://github.com/ramirez-alejo/MISO-AppMoviles-Vinilos/wiki/Retrospectiva-Iteraci%C3%B3n-1)



