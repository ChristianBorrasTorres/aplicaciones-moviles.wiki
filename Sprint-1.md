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