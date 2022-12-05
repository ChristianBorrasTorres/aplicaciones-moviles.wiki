# Proyecto Vinilos-Android
## [Inception](Inception)
### [Backlog](Backlog)
## Descripción del backlog del producto/como se hizo el cálculo de los puntos de HU
Primero que todo, y conforme a lo aprendido en el ciclo pasado se realizo la estimación de una Historia de Usuario Base en este caso la HU 06 "Consultar la información detallada de coleccionista", para lo cual se analizaron las posibles actividades a realizar y el tiempo que podría llegar a darse, asi como los puntos de historia para despues realizar el cálculo de velocidad del equipo, como se puede obrservar en el siguiente Excel [MISW-DA-CalculoVelocidad-Moviles.xlsx](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/9847071/MISW-DA-CalculoVelocidad-Moviles.xlsx), luego de ello se realizo un Planning Poker en el que se utilizo la escala Fibonacci, en esta página web https://planningpokeronline.com/, finalmente el equipo paso por cada una de las HU para calcular sus puntos, y escoger cuales serian las 8 que se iban a desarrollar, se decidio seguir las opciones planteadas por el programa, teniendo la planificación del Backlog en el primer Sprint con 2 HU, el segundo y tercero con tres, en este enlace se peude ver el video de como se realizo el cálculo de los PHU https://youtu.be/y4HrOktghFc.
# Sprint 1
## Historias de usuario vinilos
| Identificador          | Nombre       | Descripción     | Responsable | Puntos de Historia | 
|------------------------|--------------|-----------------|-------------| -------------|
| [HU01](HU01) | Consultar catálogo de álbumes | Como usuario quiero navegar el catálogo de los álbumes para escoger los que más me interesan.|@al.cardona| 3 | 
| [HU02](HU02) | Consultar la información detallada de un álbum | Como usuario quiero ver el detalle de un álbum para ampliar la información sobre él. | @al.cardona   | 5 | 

| Número          |Nombre       |HU     |
|------------------------|--------------|-----------------|
|1|Crear el servicio de consulta de la API|HU01|
|2|Crear la Activity para mostrar la información de los álbumes|HU01|
|3|Crear el layout para desplegar la información de los álbumes|HU01|
|4|Crear el adaptador de API|HU01|
|5|Crear todos los modelos: album, band, collector, prize, performer, musician, track, comment|HU01|
|6|Crear clase para convertir la respuesta de la consulta de los álbumes a objetos de tipo álbum|HU01|
|7|Crear pruebas unitarias|HU01|
|8|Crear pruebas End to End|HU01|
|9|Crear pruebas Cross Device|HU01|
|10|La vista debe ser accesible desde el listado de álbumes, al dar clic sobre el álbum del que se desea ver el detalle.|HU02|
|11|En la parte superior de la pantalla debe mostrarse una imagen de la carátula del álbum. En la parte inferior se debe mostrar toda la información disponible para dicho álbum: Nombre, fecha de lanzamiento, género y descripción, todo lo anterior se extraer desde la API de vinilos.|HU02|
|12|En el appbar de la pantalla debe estar disponible un botón para regresar al listado de álbumes.|HU02|
|13|Pruebas Unitarias de las tareas realizadas para el cumplimiento de la HU02|HU02|
|14|Pruebas E2E de las tareas realizadas para el cumplimiento de la HU02|HU02|
|15|Pruebas Cross-device de las funcionalidades de la aplicación.|HU02|


# Sprint 2
| Identificador          | Nombre       | Descripción     | Responsable | Puntos de Historia | 
|------------------------|--------------|-----------------|-------------| -------------|
| [HU03](HU03) | Consultar listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesan. | @c.borras   | 3 | 
| [HU04](HU04) | Consultar la información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él. | @c.borras | 5 | 
| [HU05](HU05) | Consultar listado de coleccionistas | Como usuario quiero consultar el listado de coleccionistas para seleccionar el que más me interese.|@c.villamilc| 3 | 

### Tareas Sprint 2
| Número          |Nombre       |HU     |
|------------------------|--------------|-----------------|
|1|En la parte superior derecha se debe evidenciar un botón que permita navegar al usuario por las otras interfaces.|HU03|
|2|En la parte superior de la pantalla se debe ver el título Artistas.|HU03|
|3|Se debe desplegar un listado de Artistas., haciendo uso del servicio dado en el BackEnd para dicha acción|HU03|
|4|En ese listado se debe observar una foto del artista en la parte izquierda, trayendo la foto del Artista de la base de datos|HU03|
|5|En ese listado se debe observar el nombre del artista en la parte derecha, trayendo la infromación desde el BackEnd.|HU03|
|6|Se debe desarrollar un enlace entre las vistas del listado de artistas y el detalle del artista, para que al hacer clic en la foto o el nombre del artista se redirija al usuario al detalle.|HU03|
|7|Pruebas Unitarias|HU03|
|8|Prueba E2E|HU03|
|9|Pruebas cross-device|HU03|
|10|En la parte superior izquierda se debe encontrar un botón tipo flecha que permita al usuario regresar a la lista de artistas, o a cualquier vista previa desde donde el usuario se haya redireccionado.|HU04|
|11|En pantalla se debe ver la imagen del artista, esto haciendo uso del servicio y la función del BackEnd.|HU04|
|12|Debajo de la imagen del artista debe haber un párrafo que permita al usuario saber más información del artista, esta debe ser traida de la descripción del músico en el BackEnd.|HU04|
|13|Pruebas Unitarias|HU04|
|14|Pruebas e2e|HU04|
|15|Pruebas Corss-device|HU04|
|16|Crear el servicio de consulta de la API|HU05|
|17|Crear layout y activity listado coleccionistas|HU05|
|18|Pruebas unitarias|HU05|
|19|Redireccionar detalle coleccionista|HU05|
|20|Prueba E2E|HU05|
|21|Pruebas cross-device|HU05|
# Sprint 3
| Identificador          | Nombre       | Descripción     | Responsable | Puntos de Historia | 
|------------------------|--------------|-----------------|-------------| -------------|
| [HU06](HU06) | Consultar la información detallada de coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales. | @c.villamilc   | 5 | 
| [HU07](HU07) | Crear álbum | Como coleccionista quiero agregar un álbum al listado. | @p.mykoda   | 5 | 
| [HU08](HU08) |  Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo. | @p.mykoda | 5 | 
### Tareas Sprint 3
| Número          |Nombre       |HU     |
|------------------------|--------------|-----------------|
|1|Crear el modelo del coleccionista|HU06|
|2|Crear view coleccionista|HU06|
|3|Crear servicio para traer la informacion del coleccionista|HU06|
|4|Crear lista desplegable artistas|HU06|
|5|Crear lista desplegable albumes|HU06|
|6|Redireccionar de la lista desplegable artistas al detalle del artista seleccionado|HU06|
|7|Redireccionar de la lista desplegable albumes al detalle del album seleccionado|HU06|
|8|Pruebas unitarias|HU06|
|9|Pruebas E2E|HU06|
|10|Cross-device testing|HU06|
|11|Crear layout y activity Crear Album|HU07|
|12|Crear servicio para guardar la informacion del nuevo album en el backend|HU07|
|13|Redireccionar la vista Crear Album al detalle del Album creado|HU07|
|14|Pruebas unitarias|HU07|
|15|Pruebas E2E|HU07|
|16|Cross-device testing|HU07|
|17|Crear layout y activity de Crear Track|HU08|
|18|Crear servicio para guardar la informacion del nuevo track y su asociación a un álbum en el backend|HU08|
|19|Redireccionar la vista Crear Track al detalle del Album asociado|HU08|
|20|Pruebas unitarias|HU08|
|21|Pruebas E2E|HU08|
|22|Cross-device testing|HU08|
# Historias que no se desarrollan en los Sprint
| Identificador          | Nombre       | Descripción     | Responsable | Puntos de Historia | 
|------------------------|--------------|-----------------|-------------| -------------|
| [HU09](HU09) | Comentar un álbum | Como coleccionista quiero comentar un álbum para dar a conocer mi opinión.|| 3| 
| [HU10](HU10) | Agregar artistas favoritos | Como coleccionista quiero agregar mis artistas favoritos para que los demás usuarios conozcan mis gustos musicales. | | 3 | 
| [HU11](HU11) | Agregar álbum a coleccionista | Como coleccionista quiero agregar un álbum para poder venderlo o intercambiarlo. |  | 2| 
| [HU12](HU12) | Agregar músicos a una banda | Como coleccionista quiero agregar quiero agregar músicos a una banda para actualziar su información. |  |3| 
| [HU13](HU13) | Crear premios | Como coleccionista quiero crear nuevos premios para poder asociarlos a los artistas. |  |3| 
| [HU14](HU14) | Agregar un premio a un artista | CComo coleccionista quiero agregar un premio a un artista para actualizar su información |  |3| 
| [HU15](HU15) | Agregar un álbum a un artista | Como coleccionista quiero agregar un álbum a un artista para actualziar su información. |  |3| 
### [Franja de reunión y Reglas](Franja-de-trabajo-y-Reglas)
|**Integrantes**   | 
|----------------  |
|Patrick Mykoda    | 
| Alba Ligia Cardona Montoya| 
|Carlos Eduardo Villamil Castañeda | 
|Christian Borrás Torres | 

|**Horario/Franja de reunión**   | 
|----------------  |
| Lunes 5:00PM   | 
| Jueves 7:00AM| 

|**Reglas de trabajo definidas por el equipo**   | 
|----------------  |
| 1.	Cumplimiento y compromiso: Cada uno de los integrantes se compromete a llegar a las reuniones con 5 minutos de antelación.   | 
| 2.	Comunicación: Se debe dar la comunicación a través de la plataforma de mensajería WhatsApp, tratar de responder a los mensajes sin pasar la media hora. | 
| 3.	Apoyo: Cada vez que algún miembro del equipo necesite ayuda en alguna de sus tareas, debe comunicarlo inmediatamente con el fin de no retrasar la entrega del producto, los miembros del equipo deberán apoyar la consulta o arreglo en el código del compañero.  | 
| 4.	Calidad: En los pull requests la persona que tenga el horario disponible, debe revisar el código y aceptarlo o dar la retroalimentación respectiva.| 
| 5.	Respeto: Cada miembro debe respetar las ideas y sugerencias de los compañeros con el fin de tener un ambiente sano y respetuoso.  | 

* _Así mismo este es el Registro y contrato hecho por el equipo:_ [Contrato (1).pdf](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/9790926/Contrato.1.pdf)
## [Mockup Figma](Mockup-Figma)
Enlace interactivo del MockUp: https://www.figma.com/proto/Bg3vP13esauYi2hTFSyXUs/Vinilos-Application?node-id=1%3A2&scaling=scale-down&page-id=0%3A1&starting-point-node-id=1%3A2

Actas de las reuniones hechas en la fase de Inception:

*[ACTA DE REUNIÓN NÚMERO UNO.pdf](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/9847352/ACTA.DE.REUNION.NUMERO.UNO.pdf)

*[ACTA DE REUNIÓN NÚMERO DOS.pdf](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/9847353/ACTA.DE.REUNION.NUMERO.DOS.pdf)
## Retrospectiva
## Retroalimentación
| Retroalimentación         | 
|------------------------|
|Evidencia reunion de equipo semana dos|
|Agregar descripción de como se hizo el cáculo de HU's|


## [Sprint 1](Sprint-1)
# [Reuniones Sprint 1](Reuniones-print-1)
# [Retrospectiva Inception](Retrospectiva)
# Documento de Arquitectura
## Información del equipo de desarrollo

| **Proyecto**     | Vinilos       | 
|----------------  |----------------|


| Grupo        | Grupo 3       | 
|----------------  |----------------|



|**Integrantes**   |   Nombre   |
|----------------  |----------------|
|                  | Patrick Mykoda | 
|                  | Alba Ligia Cardona Montoya  | 
|                  | Carlos Eduardo Villamil Castañeda         | 
|                  | Christian Borrás Torres | 

## Contexto
El grupo ha sido contratado por la empresa The Software Design Company (TSDC) para crear la
versión para dispositivos móviles de la aplicación Vinilos. Aprovechando la experiencia previa
en desarrollo de aplicaciones. En esa medida, para la versión móvil se usará una API REST que está
previamente desarrollada y es muy similar a la API que se ha utilizado en la versión web de Vinilos. El
reto principal con la versión móvil de Vinilos es replicar la funcionalidad existente, teniendo en cuenta
las restricciones de diseño que imponen los dispositivos móviles a nivel de hardware, políticas del
sistema operativo Android y su modelo de programación. La versión que liberaremos al mercado será
para dispositivos Android, por lo tanto, el desarrollo se hará utilizando el lenguaje Kotlin. 

## Requerimientos
| Identificador          | Nombre       | Descripción     | Responsable | Puntos de Historia | 
|------------------------|--------------|-----------------|-------------| -------------|
| [HU01](HU01) | Consultar catálogo de álbumes | Como usuario quiero navegar el catálogo de los álbumes para escoger los que más me interesan.|todos| 3 | 
| [HU02](HU02) | Consultar la información detallada de un álbum | Como usuario quiero ver el detalle de un álbum para ampliar la información sobre él. | todos   | 5 | 

## Control de cambios

En el control de cambios, se hace el seguimiento de los cambios solicitados aun no se han incluido puesto que no ha habido retroalimentación.

|**ID**   |  W3  |
|----------------  |----------------|
|     **Tipo**             | Diseño de tecnología |
|        **Cambio**          | Ninguno |
|          **Impacto**        |     Inicial, aun no se ha dado retroalimentación del documento    | 
|        **Decisión**          | Ninguna | 


## Vista funcional-Modelo componente-conector
![WhatsApp Image 2022-10-30 at 6 54 04 PM](https://user-images.githubusercontent.com/98656753/200205285-594674f2-ccc3-459c-b2e3-d407b3f0fe2c.jpeg)

## Vista de información-Modelo de clases (Modelo de dominio de la aplicación)
![class-diagram](https://user-images.githubusercontent.com/98656753/199753728-a3bcc1b8-173b-487c-a756-dc724c8cce80.jpeg)

## Modelo de paquetes
![Diagrama de paquetes](https://user-images.githubusercontent.com/98656753/200204320-9ac18db6-dfa2-4439-9b24-a4ebf53e7aeb.png)

## Enlace Documento de Arquitectura: [Documento.de.Arquitectura (2) (1).pdf](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/9930315/Documento.de.Arquitectura.2.1.pdf)

## Enlace Documento de Estrategia de pruebas: [Estragia de pruebas.pdf](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/9930318/Estragia.de.pruebas.pdf)

## [Resultados de la Estrategia de Pruebas](Resultados-de-la-Estrategia-de-Pruebas)
### Teniendo en cuenta las Historias de Usuario escogidas, se hizo uso solamente de test manuales, (esto es navegar a través de la aplicación desde el celular), y pruebas automatizadas con Espresso, en este punto se manifiesta que tanto para la HU1 como para la HU2, se realizo completamente la prueba E2E con las dos, integrando los casos de prueba en un solo escenario, por lo anterior no se presentaron defectos o bugs que se debieran de reportar como se evidencia en el siguiente documento:

[inventario-pruebas.xlsx](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/9947519/inventario-pruebas.xlsx)

Se puede acceder los escenarios, casos, y demás en las demás hojas del Excel:
![pruebas](https://user-images.githubusercontent.com/98656753/200210674-84052b0d-e771-4fd4-966d-b259b30b0633.png)

## [Sprint 2](Sprint-2)
# [Reuniones Sprint 2](Reuniones-print-2)
# [Retrospectiva Sprint 1](Retrospectiva-Sprint-1)
# Documento de Arquitectura
## Información del equipo de desarrollo

| **Proyecto**     | Vinilos       | 
|----------------  |----------------|


| Grupo        | Grupo 3       | 
|----------------  |----------------|



|**Integrantes**   |   Nombre   |
|----------------  |----------------|
|                  | Patrick Mykoda | 
|                  | Alba Ligia Cardona Montoya  | 
|                  | Carlos Eduardo Villamil Castañeda         | 
|                  | Christian Borrás Torres | 

## Contexto
El grupo ha sido contratado por la empresa The Software Design Company (TSDC) para crear la
versión para dispositivos móviles de la aplicación Vinilos. Aprovechando la experiencia previa
en desarrollo de aplicaciones. En esa medida, para la versión móvil se usará una API REST que está
previamente desarrollada y es muy similar a la API que se ha utilizado en la versión web de Vinilos. El
reto principal con la versión móvil de Vinilos es replicar la funcionalidad existente, teniendo en cuenta
las restricciones de diseño que imponen los dispositivos móviles a nivel de hardware, políticas del
sistema operativo Android y su modelo de programación. La versión que liberaremos al mercado será
para dispositivos Android, por lo tanto, el desarrollo se hará utilizando el lenguaje Kotlin. 

## Requerimientos
| Identificador          | Nombre       | Descripción     | Responsable | Puntos de Historia | 
|------------------------|--------------|-----------------|-------------| -------------|
| [HU03](HU03) | Consultar listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesan. | todos   | 3 | 
| [HU04](HU04) | Consultar la información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él. | todos | 5 | 
| [HU05](HU05) | Consultar listado de coleccionistas | Como usuario quiero consultar el listado de coleccionistas para seleccionar el que más me interese.|todos| 3 | 

## Control de cambios

En el control de cambios, se hace el seguimiento de los cambios solicitados aun no se han incluido puesto que no ha habido retroalimentación.

|**ID**   |  W6  |
|----------------  |----------------|
|     **Tipo**             | Diseño de tecnología |
|        **Cambio**          | Se agregaron nuevas funcionalidades a la aplicación, tanto en estructura como para mejorar su rendimiento, primero se agregaron 3 nuevas historias de usuario, las cuales hicieron uso del Adapter, Repository, ViewModel, etc. así mismo se agrego corrutinas, y se conecto la información a la base de datos Room, para optimizar el código se hizo uso de Lint, y se hizo el debido arreglo de los errores o fallos que se observaron gracias a su uso. |
|          **Impacto**        |     Se expandió el uso de memoria de la aplicación al agregar las distintas HU, no se observo impedimento alguno para aplicar las corrutinas ni los demás elementos del Sprint, se puede evidenciar una clara mejora en el rendimiento de la aplicación con las implementaciones    | 
|        **Decisión**          | Se tratara de aplicar lo diseñado e implementado a las HU faltantes teniendo en cuenta que para el próximo sprint se propenderá para que la aplicación quede lo suficientemente bien para un MVP  | 


## Vista funcional-Modelo componente-conector
![DiagramaComponentes_AppVinilos vpd](https://user-images.githubusercontent.com/98656753/202945593-3a3c595d-99ee-4770-96e2-01dd9586621d.png)

## Vista de información-Modelo de clases (Modelo de dominio de la aplicación)
![class-diagram](https://user-images.githubusercontent.com/98656753/199753728-a3bcc1b8-173b-487c-a756-dc724c8cce80.jpeg)

## Modelo de paquetes
![Paquete de diagramas](https://user-images.githubusercontent.com/98656753/202945562-9280474f-a56d-4791-a25a-c7dbe301f7be.jpeg)

## Enlace Documento de Arquitectura: 
[Documento de Arquitectura Sprint 2.pdf](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/10051914/Documento.de.Arquitectura.Sprint.2.pdf)

## Enlace Documento de Estrategia de pruebas: 
[Estragia.de.pruebas Semana 6.pdf](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/10053397/Estragia.de.pruebas.Semana.6.pdf)

## Reflexión Estimación Sprint 1 y Burndownchart
En la implementación de las tareas asignadas se revisó la estimación realizada para el Sprint 1 respecto a la ejecución real, lo que llevo a realización del siguiente cuadro:
![cuadro sprint 1](https://user-images.githubusercontent.com/98656753/202945908-f16383b0-2894-4cbd-8e54-df8c5da276f9.png)
A continuación se hizo una revisión del Burndown Chart como evidencia del avance
durante el Sprint:
![burndownchart](https://user-images.githubusercontent.com/98656753/202946028-7639f76d-e4ca-4097-8825-375f0b3f7193.png)
## [Detalle de las micro optimizaciones](Detalle-de-las-micro-optimizaciones)
Las micro optimizaciones realizadas y su detalle se pueden evidenciar tanto en la rama dispuesta para estas, asi mismo se presenta un documento con lo detallado:
[OPTIMIZACION_LINT.pdf](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/10052496/OPTIMIZACION_LINT.pdf)

## [Resultados de la Estrategia de Pruebas Sprint 2](Resultados-de-la-Estrategia-de-Pruebas-Sprint-2)

### Teniendo en cuenta las Historias de Usuario escogidas, se hizo uso de test manuales, (esto es navegar a través de la aplicación desde el celular), pruebas automatizadas con Espresso, en este punto se manifiesta que algunas historias se juntan, asi mismo se utilizo Android Monkeys y Firebase testlab, por lo anterior no se presentaron defectos o bugs que se debieran de reportar como se evidencia en el siguiente documento:

[inventario-pruebas Sprint 2.xlsx](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/10052492/inventario-pruebas.Sprint.2.xlsx)

Se puede acceder los escenarios, casos, y demás en las demás hojas del Excel:
![pruebas](https://user-images.githubusercontent.com/98656753/200210674-84052b0d-e771-4fd4-966d-b259b30b0633.png)
## [Resultados del perfilamiento](Resultados-del-perfilamiento)
[Reporte de perfilamiento de la app.pdf](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/10053399/Reporte.de.perfilamiento.de.la.app.pdf)

Videos:

https://youtu.be/gAUvfHjG93Y

https://youtu.be/enyYy8bRWhY

## [Sprint 3](Sprint-3)
# [Reuniones Sprint 3](Reuniones-print-3)
# [Retrospectiva Sprint 2](Retrospectiva-Sprint-2)
# Documento de Arquitectura
## Información del equipo de desarrollo

| **Proyecto**     | Vinilos       | 
|----------------  |----------------|


| Grupo        | Grupo 3       | 
|----------------  |----------------|



|**Integrantes**   |   Nombre   |
|----------------  |----------------|
|                  | Patrick Mykoda | 
|                  | Alba Ligia Cardona Montoya  | 
|                  | Carlos Eduardo Villamil Castañeda         | 
|                  | Christian Borrás Torres | 

## Contexto
El grupo ha sido contratado por la empresa The Software Design Company (TSDC) para crear la
versión para dispositivos móviles de la aplicación Vinilos. Aprovechando la experiencia previa
en desarrollo de aplicaciones. En esa medida, para la versión móvil se usará una API REST que está
previamente desarrollada y es muy similar a la API que se ha utilizado en la versión web de Vinilos. El
reto principal con la versión móvil de Vinilos es replicar la funcionalidad existente, teniendo en cuenta
las restricciones de diseño que imponen los dispositivos móviles a nivel de hardware, políticas del
sistema operativo Android y su modelo de programación. La versión que liberaremos al mercado será
para dispositivos Android, por lo tanto, el desarrollo se hará utilizando el lenguaje Kotlin. 

## Requerimientos
| Identificador          | Nombre       | Descripción     | Responsable | Puntos de Historia | 
|------------------------|--------------|-----------------|-------------| -------------|
| [HU06](HU06) | Consultar la información detallada de coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales. | @c.villamilc   | 5 | 
| [HU07](HU07) | Crear álbum | Como coleccionista quiero agregar un álbum al listado. | @p.mykoda   | 5 | 
| [HU08](HU08) |  Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo. | @p.mykoda | 5 | 

## Control de cambios

En el control de cambios, se hace el seguimiento de los cambios solicitados aun no se han incluido puesto que no ha habido retroalimentación.

|**ID**   |  W8  |
|----------------  |----------------|
|     **Tipo**             | Diseño de tecnología |
|        **Cambio**          | No se realizaron mayores micro optimizaciones al código, teniendo en cuenta el uso de cache para las imágenes, el uso de Room como base de datos, y las micro optimizaciones que se hacen con las nuevas historias de usuario agregadas, no obstante, si se realizaron las respectivas pruebas de accesibilidad, y se trato de hacer arreglos a aquellas sugerencias que dictaminaba la aplicación, así mismo, se realizo el ejercicio de internacionalización. |
|          **Impacto**        |     La aplicación consume un poco más de recursos debido a las nuevas funcionalidades agregadas, no obstante, no se observa que genere errores o inconvenientes al momento de arrancarla o crearla, finalmente se obtiene una mayor accesibilidad en la aplicación.   | 
|        **Decisión**          | Aumentar la accesibilidad de la aplicación para que los usuarios, (sean estos sin discapacidad, extranjeros etc…), tengan la posibilidad de hacer uso de ella sin ninguna dificultad  | 


## Vista funcional-Modelo componente-conector
![WhatsApp Image 2022-12-04 at 5 17 06 PM](https://user-images.githubusercontent.com/98656753/205547747-c6c5ea7b-2333-4ffa-b22d-a983a0238a3b.jpeg)


## Vista de información-Modelo de clases (Modelo de dominio de la aplicación)
![class-diagram](https://user-images.githubusercontent.com/98656753/199753728-a3bcc1b8-173b-487c-a756-dc724c8cce80.jpeg)

## Modelo de paquetes
![Paquete de diagramas](https://user-images.githubusercontent.com/98656753/202945562-9280474f-a56d-4791-a25a-c7dbe301f7be.jpeg)

## Enlace Documento de Arquitectura: 

[Documento.de.Arquitectura.Sprint.3.pdf](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/10150572/Documento.de.Arquitectura.Sprint.3.pdf)

## Enlace Documento de Estrategia de pruebas: 

[Estragia.de.pruebas.Semana.8.pdf](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/10150579/Estragia.de.pruebas.Semana.8.pdf)

## Reflexión Estimación Sprint 2 y Burndownchart
En la implementación de las tareas asignadas se revisó la estimación realizada para el Sprint 2 y como se cumplio con las misma, cabe agregar que el tiempo estimado (exactamente 11 horas) fue lo que realmente se utilizo:
![reflexion estimacion](https://user-images.githubusercontent.com/98656753/205520012-49949ac1-fe19-454c-92cb-befb57b4b475.png)
A continuación se hizo una revisión del Burndown Chart como evidencia del avance
durante el Sprint 2:
![burndown chart](https://user-images.githubusercontent.com/98656753/205520022-c64fbca5-69d8-411d-8b4f-97b896e8ca8c.png)

## [Detalle de las micro optimizaciones](Detalle-de-las-micro-optimizaciones)
Las micro optimizaciones realizadas y su detalle se pueden evidenciar tanto en la rama dispuesta para estas, asi mismo se presenta un documento con lo detallado:
[OPTIMIZACION_LINT.pdf](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/10052496/OPTIMIZACION_LINT.pdf)

## [Resultados de la Estrategia de Pruebas Sprint 3](Resultados-de-la-Estrategia-de-Pruebas-Sprint-3)
### Teniendo en cuenta las Historias de Usuario escogidas, se hizo uso de test manuales, (esto es navegar a través de la aplicación desde el celular), pruebas automatizadas con Espresso, en este punto se manifiesta que algunas historias se juntan, asi mismo se utilizo pruebas de reconocimiento con Android Monkeys (aleatorias) y Firebase testlab (exploratorias sistemáticas), Test de accesibilidad que se encuentra en un documento aparte con sus respectivos resultados, por lo anterior no se presentaron defectos o bugs que se debieran de reportar como se evidencia en el siguiente documento:

[inventario-pruebas.Sprint.3.xlsx](https://github.com/ChristianBorrasTorres/aplicaciones-moviles/files/10150533/inventario-pruebas.Sprint.3.xlsx)

Se puede acceder los escenarios, casos, y demás en las demás hojas del Excel:
![pruebas](https://user-images.githubusercontent.com/98656753/200210674-84052b0d-e771-4fd4-966d-b259b30b0633.png)

## [Resultados del perfilamiento Sprint 3](Resultados-del-perfilamiento-Sprint-3)

## [Revisión/Analisis de accesibilidad](Revisión-de-accesibilidad)

## [Resultados de revisión de accesibilidad](Resultados-de-revisión-de-accesibilidad)
## [Internacionalización](Internacionalización)