# Visualización G1 - 18/19 -
ID de Opera: [Grupo 12](http://opera.eii.us.es/egc/public/trabajo/ver/id/117) 
### Miembros

* Bellido Cuesta, José Manuel
* Carmona Fombella, José Antonio
* Martínez Figueroa, Pablo
* Montaño Aguilera, Antonio Manuel
* Viñas Ordóñez, Alicia

### Resumen - x
> Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Un buen resumen contendrá el problema que se ha tratado, por qué es un problema importante, la solución que se ha planteado, por qué es una buena solución y algunas conclusiones del trabajo. No suele exceder los 600 caracteres.

### Introducción y contexto - x
>Se pondrá en contexto el proyecto elegido y los aspectos fundamentales para entender el resto del documento. La introducción es como un resumen ampliado.

### Descripción del Sistema - x
>Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto descriptiva como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

### Planificación del Proyecto
>Se presentará la planificación del trabajo y qué tareas se han hecho. Haciendo hincapié en el reparto de tareas. Es importante que estén explícitas las iteraciones funcionales que se han realizado por parte de los miembro del equipo. Tenga muy en cuenta lo expresado en la sección 2.2.2 del [enunciado del proyecto](https://1984.lsi.us.es/wiki-egc/index.php/Archivo:TrabajoEGC_17_18.pdf) en cuánto a división de tareas. Recuerde que también entregará el diario del grupo por lo que no es necesario que aquí detalle lo que va en ese entregable.

### Entorno de Desarrollo
>Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo.

## Gestión del Cambio
> Se describirá el proceso de gestión de incidencias, cambio y depuración que ha seguido en el proyecto. También deberá enlazar partes de su proyectos donde se evidencie que ha seguido ese proceso.

>La gestión de incidencias debería contener explícitamente dos apartados. Uno de cómo se han gestionado la incidencias internas y otro el cómo se han gestionado y se ofrece protocolo para gestionar las incidencias externas tanto las recibidas como las que se reporten a otros subsistemas.

>Cuando una incidencia esté relacionada con un  _commit_, señalar el  _commit_  dentro de la propia incidencia y viceversa.

### Roles

En el equipo existirán 4 roles respecto a la gestión de código e incidencias:
- __Creador:__ Persona que inicia la incidencia con el objetivo de generar un cambio. 
- __Responsable:__ Su rol implica velar por que la incidencia se lleve a cabo de forma correcta.
- __Encargado:__ Su labor es llevar a cabo los cambios necesarios para solventar la incidencia.
- __Verificador:__ Debe comprobar que los cambios cumplen con los objetivos marcados. 



### Gestión de incidencias internas

Cualquier miembro del equipo podrá crear una nueva incidencia. Para crearla, el miembro en cuestión deberá informar previamente al resto del equipo y, seguidamente, procederá a su creación en la herramienta de tracking. Dicho miembro, toma el rol de __Creador__.

Durante el proceso de creación, se deberá asignar la incidencia al responsable de la iteración funcional a la que esta pertenece. Si se trata de una incidencia de carácter general, se asignará al coordinador. Esta persona pasará a ser la __Responsable__ de la incidencia. Automáticamente, tras su creación, la incidencia tendrá asignado el estado ``Nueva``.

El __Responsable__ está encargado de aceptar la incidencia, si lo considera oportuno, y junto a ello, asignarle a un miembro del equipo la realización de la misma. Dicha persona será el __Encargado__. Por tanto, el __Responsable__ deberá escribir un comentario en el _log_ de la _issue_ con el siguiente formato: "__Encargado:__ @_nickname_", donde _nickname_ se sustituirá por el nombre de usuario del miembro en cuestión. Una vez realizados estos pasos, el __Responsable__ cambiará el estado de la incidencia a ``Aceptado``.

Cuando el __Encargado__ esté preparado para analizar la incidencia y comenzar con los cambios, cambiará el estado de la misma a ``Comenzado``.

El __Encargado__, una vez realizado los cambios necesarios para el cumplimiento de la incidencia, cambiará su estado a ``Arreglado``. En caso de que el __Responsable__ haya tomado también el rol de __Encargado__, cuando pase la incidencia a estado ``Arreglado`` deberá asignársela a un miembro diferente del equipo para que lleve a cabo el rol de __Verificador__. Además, deberá escribir un comentario en el _log_ de la _issue_ con el siguiente formato: "__Verificador:__ @_nickname_", donde _nickname_ se sustituirá por el nombre de usuario del miembro en cuestión.

Una vez la incidencia se encuentre en estado ``Arreglado``, el __Verificador__, que por defecto es a su vez el __Responsable__, deberá comprobar que los cambios cumplen con los objetivos marcados. Si es así, cambiará el estado de la incidencia a ``Verificado``.

Por último, será el __Responsable__ el que cambie la incidencia al estado ``Cerrado``, previo cierre de la misma.

#### Plantilla de incidencias internas
___Título:___  Conciso, expresará la idea general en aproximadamente una línea. Según el siguiente orden de preferencia se usarán: participios, infinitivos y sustantivos.
__Descripción:__ Debe contar con un nivel de detalle suficiente como para que los demás miembros puedan comprender y/o reproducir la incidencia. Cuando una incidencia esté relacionada con un _commit_, se deberá referenciar al mismo dentro de la propia incidencia usando el siguiente formato: "Vinculado al _commit_ _commitSHA_", donde _commitSHA_ hace referencia a la función SHA-1 aplicada sobre el _commit_. En el caso de que la incidencia informase sobre un bug, este campo deberá incluir los pasos para reproducir el problema, la salida esperada y la obtenida y cualquier información adicional que sea de ayuda. <sup>1</sup>

 \* _Línea en blanco_\*
 
__Rama:__ Se indica la rama relacionada con la incidencia.
<hr>

Es importante denotar que la palabra ___Título___ no debe aparecer en la propia incidencia, solo el contenido al que esta hace alusión. Sin embargo, en el caso de la __Descripción__ y la __Rama__, deberán aparecer tanto estas dos palabras clave (estiladas en __negrita__) como el contenido indicado más arriba.

<sup>1</sup> _Cómo informar de un bug,_ [Tema 2: Gestión de incidencias](https://hdvirtual.us.es/discovirt/index.php/s/rp2o6K9ZRge3RXT#pdfviewer) (Diapositiva 25)

### Gestión de incidencias externas

<u>Hacia otro subsistema </u>
Cuando un miembro del equipo encuentre alguna incidencia relacionada con otro subsistema, este deberá informar al resto del equipo antes de proceder a su creación. Esta nueva incidencia será asignada al coordinador del equipo, que se encargará de comunicarla y posteriormente crearla en el repositorio en común con los demás coordinadores.  __PENDIENTE DE COPIAR DEL PROYECTO PRINCIPAL__

<u>Hacia nuestro subsistema</u>
Cuando otro equipo de desarrollo encuentre una incidencia, esta se comunicará al coordinador mediante el sistema de tracking del repositorio en común con el resto de coordinadores. El coordinador será entonces el encargado de aceptarla y añadirla a nuestro propio sistema, informando previamente a todos los miembros. La nueva incidencia quedará asignada al responsable de la iteración funcional correspondiente  __PENDIENTE DE COPIAR DEL PROYECTO PRINCIPAL__



#### Plantilla de incidencias externas
___Título:___ Conciso, expresará la idea general en aproximadamente una línea. Según el siguiente orden de preferencia se usarán: participios, infinitivos y sustantivos.
__Descripción:__ Debe contar con un nivel de detalle suficiente como para que los demás miembros puedan comprender y/o reproducir la incidencia. Cuando una incidencia esté relacionada con un commit, se deberá referenciar al mismo dentro de la propia incidencia usando el siguiente formato: "Vinculado al commit _commitSHA_", donde _commitSHA_ hace referencia a la función SHA-1 aplicada sobre el commit. En el caso de que la incidencia informase sobre un bug, este campo deberá incluir los pasos para reproducir el problema, la salida esperada y la obtenida y cualquier información adicional que sea de ayuda. <sup>1</sup>

 \* _Línea en blanco_\*
 
__Subsistema:__ Se indica el subsistema relacionado con la incidencia.
<hr>

Es importante denotar que la palabra ___Título___ no debe aparecer en la propia incidencia, solo el contenido al que esta hace alusión. Sin embargo, en el caso de la __Descripción__ y el __Subsistema__, deberán aparecer tanto estas dos palabras clave (estiladas en __negrita__) como el contenido indicado más arriba.

<sup>1</sup> _Cómo informar de un bug,_ [Tema 2: Gestión de incidencias](https://hdvirtual.us.es/discovirt/index.php/s/rp2o6K9ZRge3RXT#pdfviewer) (Diapositiva 25)


## Gestión del Código Fuente
>Se explicarán los procesos, técnicas y herramientas para la gestión del código del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

>-   Guía de cómo y cuándo hacer  _commits_: de enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
>-   _Usage model_  del repositorio: ¿cómo se gestiona el repositorio?

<u>Datos a almacenar</u>

En el repositorio se guardarán las pruebas, documentos, ficheros de configuración y cualquier otro archivo que resulte de interés para el proyecto. Archivos de carácter temporal o binarios si hubiese, quedarán excluidos del repositorio.

### Usage Model

<u>Gestión de ramas</u>

En el repositorio existirán dos ramas de principal importancia:

 - _master_: Rama en la que se encuentra todo el código desplegable que haya superado las pruebas tanto específicas como de integración si las hubiera.  Solo el coordinador tendrá permiso para poder hacer _commit_ en esta rama.
 - _develop_: Rama común a todos los miembros donde se realizarán las pruebas de integración y específicas antes de pasar a la rama _master_. En ella se agrupan todas las iteraciones funcionales. Todos los miembros podrán hacer _commit_ en esta rama.
 
Además, por cada iteración funcional se hará un _branch_ a partir de la rama _develop_ que contendrá los cambios relacionados con dicha funcionalidad. Todos los miembros del equipo podrán hacer _commit_ en cada una de estas ramas, pues todos ellos podrán colaborar en las diferentes iteraciones funcionales.

Generalmente, se realizarán _merges_ de ramas de funcionalidad a la _develop_ únicamente cuando la iteración funcional se haya implementado. No obstante, en el caso en el que otro miembro del equipo necesite ciertas funcionalidades, se podrá hacer _merge_ a la rama _develop_ incluso si la iteración no está terminada.

Respecto a la realización de _merges_ desde la rama _develop_ a las funcionales, se podrán traer los cambios siempre y cuando se requiera de una funcionalidad existente en esta última.

Cualquier miembro del equipo que quiera realizar _merge_ deberá notificar previamente al resto del equipo, y deberá ajustarse a las condiciones definidas previamente en el documento. Esto es, el motivo y la frecuencia de estas operaciones.

_MERGE/COMMIT A MASTER_

Al hacer referencia a una iteración funcional, las ramas del repositorio serán cerradas cuando esta se considere implementada. Es decir, se procederá al cierre de una rama previo _merge_ con la principal cuando las _issues_ relacionadas (que hacen referencia a la funcionalidad) se encuentren en el estado ``Verificado`` y ``Cerrado``.

<u>Realización de _commits_ </u>

La realización de un _commit_ viene definida por las siguientes reglas:

* Un _commit_ debe de contener tan solo cambios referentes a una única incidencia.
* ~~Deberá realizarse un _commit_ cuando la incidencia relacionada se encuentre en estado Arreglado~~
* Los mensajes de los _commit_ deben de ser al mismo tiempo cortos y descriptivos. Además, se deberá seguir la plantilla propuesta más abajo.
* Los _commits_ deberán realizarse a la rama a la que la _issue_ haga referencia y nunca sobre la master. En cuanto a la rama develop, solo estará permitido realizar _commit_ tras un _merge_ con el objetivo de fusionar los cambios efectivamente o si una _issue_ refenciase a esta rama.

#### Plantilla para la realización de _commit_  <sup>1, 2</sup>
_\<Tipo\> y Título:_ Breve y conciso. Expresa la idea general en una línea. Preferencia por participios, infinitivos y sustantivos. El campo tipo hará referencia a uno de los siguientes valores:

 - __feat:__ Nueva funcionalidad.
 - __fix:__ Se ha arreglado un bug.
 - __docs:__ Cambios en la documentación.
 - __style:__ Formateo, falta de `;`, etc. Sin cambios en el código.
 - __refactor:__ Refactorización aplicada al código.
 - __test:__ Añadir nuevos tests, refactorizar los existentes. Sin cambios en el código en producción.
 - __chore:__ Actualización de tareas generales. Sin cambios en el código.

_Descripción:_ Debe contar con un nivel de detalle suficiente como para que los demás miembros puedan comprender el cambio realizado. Cuando un _commit_ esté relacionado con una incidencia abierta, señalar la misma dentro del mismo.

 \* _Línea en blanco_\*
 
(Optativo) _Pie:_ Indicar las incidencias que se cierran con la realización del _commit_ usando el prefijo "Closes" y el número de la incidencia (precedidos por "#"). En caso de referenciar a más de una se separarán sus números con comas.
<hr>

Es importante denotar que las palabras clave _Tipo, Título, Descripción y Pie_ no deben aparecer en un mensaje real de _commit_. El único propósito de las mismas es el de clarificar los apartados que se deben redactar y el contenido de los mismos.

<sup>1</sup> Esta plantilla es una versión adaptada de la que se puede encontrar en la sección _¿Cómo y cuándo hacer commit?_ del [Tema 3: Gestión del código fuente](https://hdvirtual.us.es/discovirt/index.php/s/x4R65cEHdeHrJoj#pdfviewer) (Diapositiva 57)
<sup>2</sup> Esta plantilla contiene elementos adaptados de la guía [_Karma - Git Commit Msg_](http://karma-runner.github.io/0.10/dev/git-commit-msg.html)

## Gestión de la construcción e integración continua  - x
>Se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

>-   Proceso de integración continua que usa
>-   Herramientas está usando para dar soporte a ese proceso
 
## Gestión de liberaciones, despliegue y entregas - x/2
>Se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

>-   Proceso definido para las liberaciones
>-   Proceso definido para el despliegue
>-   Proceso definido para las entregas
>-   Política de nombrado e identificación de los entregables.

## Mapa de Herramientas  - x

>Se dará un esquema de cómo se conectan las herramientas que se usan en el proyecto, qué relaciones tienen o qué relaciones propondría añadir. No olvide explicar bien el mapa de herramientas. Se trata del mapa de herramientas de gestión de la configuración. El mapa de herramientas que se usen para el desarrollo (como bases de datos u otros) no es necesario que aparezca aquí.

## Ejercicio de Propuesta de Cambio  - x

>Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

## Conclusiones y trabajo futuro  - x

>Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega