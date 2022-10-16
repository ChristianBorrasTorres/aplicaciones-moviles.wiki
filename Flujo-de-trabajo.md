## GitFlow base


A continuación se propone el flujo de trabajo base para el desarrollo del proyecto del curso, teniendo en cuento que se solicito por parte de los docentes el uso de GitFlow.

### Repositorios
---

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
|  Backend-Grupo3 | https://github.com/ChristianBorrasTorres/BackVynils  | Repositorio para colaboración del proyecto   |
|  Front-Grupo3 |https://github.com/ChristianBorrasTorres/aplicaciones-moviles  | Repositorio para colaboración del proyecto   |

  
### Ramas
---
  
|Nombre rama   |PropÃ³sito   |
|---|---|
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aunque­ se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|Desarrollo   | En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

### Flujo
---

![Diagrama sin título drawio](https://user-images.githubusercontent.com/98656753/187050831-2e9f9415-9e7c-491e-b723-d2fb480b0cb8.png)

  
### Acuerdos
---
  
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creación y clonación de repositorios, actualizaciones e integraciones (mezclas).

|Acción   |Quién   |Cuando   |Donde   |
|---|---|---|---|
|Creacion de rama feature|Persona asignada a desarrollar la HU|En el inicio del desarrollo de la HU|En el repositorio de BE y FE|
|Realizar commit a la rama feature|Persona asignada a desarrollar la HU|Cada vez que haya una modificación|En el repositorio de BE y FE|
|Merge a develop|Persona asignada a desarrollar la HU|Una vez finalizado el feature y esten listas las pruebas de la funcionalidad|En el repositorio de BE y FE|
|Creacion y merge rama release|Equipo|Una vez finalizadas todas las HUs de un sprint|En el repositorio de BE y FE|
|Merge rama master/main|Equipo|Una vez aprobadas las funcionalidades por el PO|En el repositorio de BE y FE|
|Creacion rama hotfix|Persona que identifico un bug y fue asignado a su resolucion|Cuando se encuentre un bug y se deba resolver|En el repositorio de BE y FE|