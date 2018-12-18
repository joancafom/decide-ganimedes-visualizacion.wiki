

# Visualización G1  - 18/19 -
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

### Gestión de incidencias

#### Etiquetas: prioridades y tipos
Se establecerán diferentes tipos de etiquetas con el objetivo de categorizar las incidencias y tener un acceso más rápido y ordenado a las mismas. 
Dependiendo del ámbito al que la etiqueta haga referencia, diferenciaremos dos clases:

* __Etiquetas de prioridad__ 
	 Designan la importancia o precedencia de una incidencia respecto a otra.
	 `prioridad:crítica` `prioridad:alta` `prioridad:media` `prioridad:baja` 

* __Etiquetas de tipología de incidencia__
	Clasifican la incidencia según el contenido principal de la misma.
	`bug` `ayuda` `mejora` `duplicado` `inválido` `wontfix` `pregunta`

Para la gestión de incidencias se usará la [herramienta de tracking](https://github.com/Eddydpyl/decide-ganimedes/issues) que provee la plataforma GitHub.

#### Estado
Durante el proyecto las incidencias evolucionarán a través de una serie de estados, que nos indicarán en la situación en la que estas se encuentran. Una incidencia podrá pasar de un estado a otro si cumple con los requisitos y sigue el presente modelo. Muchos de los estados poseen reglas de automatización en la plataforma, por lo que en contadas ocasiones no será necesario gestionar las incidencias manualmente. Independientemente de esto, es siempre recomendable comprobar el estado de las incidencias, y alterarlo si fuese necesario, manualmente.

A continuación, se muestran los estados en los que una incidencia puede encontrarse:

* ``Nuevo``: Por defecto las incidencias recién creadas se añadirán a este estado.
* ``Aceptado``: En él se encuentran las incidencias en estado _'Nuevo'_ que tras una revisión han sido aprobadas, pero siguen estando pendiente de ser ejecutadas. También se encuentran en él aquellas incidencias cerradas que vuelvan a ser abiertas.
*  ``Comenzado``: Las incidencias sobre las que actualmente se está trabajando. 
* ``Arreglado``: Se encuentran las incidencias que recientemente acaban de ser terminadas y esperan la revisión para pasar al status de _'Verificado'_.
* ``Verificado``: Estado al que pasan aquellas incidencias que han recibido una revisión satisfactoria.
* ``Cerrado``: Estado al que pertenecen todas las incidencias que se han dado por finalizadas oficialmente tras una revisión.


### Roles

Durante cada proceso de gestión de una incidencia, se verán involucrados los siguientes roles:
- __Creador:__ Inicia la incidencia con el objetivo de generar un cambio. 
- __Responsable:__ Vela por que el proceso de gestión de la incidencia se lleve a cabo de forma correcta.
- __Encargado:__ Lleva a cabo los cambios necesarios para solventar la incidencia.
- __Verificador:__ Comprueba que los cambios realizados por el Encargado cumplen con los objetivos marcados. 



### Gestión de incidencias internas

Cualquier miembro del equipo puede crear una nueva incidencia. 	En primer lugar, la persona que desee crear una incidencia debe informar al resto del equipo. Será solo entonces cuando podrá proceder a la creación de la incidencia en la herramienta de gestión. El miembro del equipo que crea la incidencia es conocido en el proceso de gestión de la misma como el __Creador__.

Durante la creación de la incidencia, esta debe asignarse a una persona. En nuestro contexto, el __Creador__ se la asignará al responsable de la iteración funcional a la que pertenece la incidencia. Sin embargo, si la incidencia que se quiere crear es de carácter general y, por lo tanto, no pertenece a ninguna iteración funcional, se le asignará al coordinador del equipo. La persona a la cual el __Creador__ asigna la incidencia tomará el rol de __Responsable__ de la misma. Una vez asignada y creada la incidencia, automáticamente pasará a estar en el estado ``Nuevo``.

El __Responsable__ de la incidencia debe analizarla y decidir si se aceptará. En caso de que así sea, le asignará a un miembro del equipo la realización de la misma. Dicha persona será el __Encargado__ de la incidencia. El __Responsable__ deberá dejar constancia de esta asignación en el _log_ de la incidencia, mediante un comentario que seguirá el siguiente formato: "__Encargado:__ @_nickname_", donde _nickname_ se sustituirá por el nombre de usuario del miembro en cuestión. Una vez realizados estos pasos, el __Responsable__ cambiará el estado de la incidencia a ``Aceptado``. En el caso de que el __Responsable__ no considere oportuna la aceptación de la incidencia, cambiará su estado a ``Cerrado``, dándose por finalizada su gestión.

Cuando el __Encargado__ se haya informado sobre la incidencia y esté preparado para comenzar con los cambios, cambiará el estado de la misma a ``Comenzado``.

Una vez el __Encargado__ considere que ha completado los cambios necesarios para la resolución de la incidencia, cambiará su estado a ``Arreglado``. En caso de que el __Responsable__ haya desempeñado también el rol de __Encargado__, cuando cambie la incidencia a estado ``Arreglado`` deberá asignársela a un miembro diferente del equipo para que desempeñe el rol de __Verificador__. Además, deberá dejar constancia de esta asignación en el _log_ de la incidencia, mediante un comentario que seguirá el siguiente formato: "__Verificador:__ @_nickname_", donde _nickname_ se sustituirá por el nombre de usuario del miembro en cuestión.

Una vez la incidencia se encuentre en estado ``Arreglado``, el __Verificador__, que por defecto es a su vez el __Responsable__, deberá comprobar que los cambios cumplen con los objetivos marcados. Si es así, cambiará el estado de la incidencia a ``Verificado``. Si por el contrario, el __Verificador__ considera que no se cumple con los objetivos, cambiará el estado de la incidencia a ``Aceptado`` y dejará constancia de la reprobación mediante un comentario en el _log_ de la incidencia que seguirá el siguiente formato: "__[Reprobada]__ _Motivos_", donde _Motivos_ se sustituirá por una explicación suficientemente detallada de los motivos de la reprobación.

Por último, será el __Responsable__ quien cambie las incidencias de estado ``Verificado`` a estado ``Cerrado``.

#### Plantilla de incidencias internas
___Título:___  Debe ser conciso y expresar la idea general de la incidencia en aproximadamente una línea. En su redacción, se seguirá el siguiente orden de preferencia: participios, infinitivos y sustantivos.

__Descripción:__ Debe contar con un nivel de detalle suficiente como para que los miembros que no hayan creado la incidencia puedan comprenderla y/o reproducirla.
Cuando una incidencia esté relacionada con un _commit_, se deberá referenciar al mismo dentro de la propia incidencia usando el siguiente formato: "Vinculado al _commit_ _commitSHA_", donde _commitSHA_ hace referencia a la función SHA-1 aplicada sobre el _commit_.
En el caso de que la incidencia informe sobre un _bug_, este campo deberá incluir los pasos necesarios para reproducir el problema, la salida esperada y la obtenida y cualquier información adicional que sea de ayuda. <sup>1</sup>

 \* _Línea en blanco_\*
 
__Rama:__ Se indica la rama relacionada con la incidencia.
<hr>

Es importante denotar que la palabra ___Título___ no debe aparecer en la propia incidencia, solo el contenido al que esta hace alusión. Sin embargo, en el caso de la __Descripción__ y la __Rama__, deberán aparecer tanto estas dos palabras clave (estiladas en __negrita__) como el contenido indicado más arriba.

<sup>1</sup> _Cómo informar de un bug,_ [Tema 2: Gestión de incidencias](https://hdvirtual.us.es/discovirt/index.php/s/rp2o6K9ZRge3RXT#pdfviewer) (Diapositiva 25)

### Gestión de incidencias externas

<u>Hacia otro subsistema </u>

Cualquier miembro del equipo puede crear una nueva incidencia relacionada con otro subsistema. En primer lugar, la persona que desee crear una incidencia debe informar al resto del equipo. Será solo entonces cuando podrá proceder a la creación de la incidencia en la herramienta de gestión. El miembro del equipo que crea la incidencia es conocido internamente en el proceso de gestión de la misma como el __Creador__.

Durante la creación de la incidencia, esta debe asignarse a una persona. En nuestro contexto, el __Creador__ se la asignará al coordinador del equipo. La persona a la cual el __Creador__ asigna la incidencia tomará internamente el rol de __Responsable__ de la misma. Una vez asignada y creada la incidencia, automáticamente pasará a estar en el estado ``Nuevo``.

El __Responsable__ se encargará de comunicar la incidencia al subsistema con el que está relacionada y posteriormente crearla en el repositorio en común con los demás coordinadores.

__PENDIENTE DE DEFINIR EL PROTOCOLO COMÚN ENTRE SUBSISTEMAS__

<u>Hacia nuestro subsistema</u>

Cuando otro equipo de desarrollo encuentre una incidencia, esta se comunicará al coordinador del equipo mediante el sistema de gestión de incidencias del repositorio en común con el resto de coordinadores.

El coordinador será entonces el encargado de aceptar la incidencia y crearla en nuestro propio sistema.  Primeramente, debe informar al resto del equipo y será solo entonces cuando podrá proceder a la creación de la incidencia en la herramienta de gestión. El miembro del equipo que crea la incidencia es conocido internamente en el proceso de gestión de la misma como el __Creador__.

Durante la creación de la incidencia, esta debe asignarse a una persona. En nuestro contexto, el __Creador__ se la asignará al responsable de la iteración funcional a la que pertenece la incidencia. Sin embargo, si la incidencia que se quiere crear es de carácter general y, por lo tanto, no pertenece a ninguna iteración funcional, se le asignará al coordinador del equipo. La persona a la cual el __Creador__ asigna la incidencia tomará el rol de __Responsable__ de la misma. Una vez asignada y creada la incidencia, automáticamente pasará a estar en el estado ``Nuevo``.

__PENDIENTE DE DEFINIR EL PROTOCOLO COMÚN ENTRE SUBSISTEMAS__



#### Plantilla de incidencias externas
___Título:___  Debe ser conciso y expresar la idea general de la incidencia en aproximadamente una línea. En su redacción, se seguirá el siguiente orden de preferencia: participios, infinitivos y sustantivos.

__Descripción:__ Debe contar con un nivel de detalle suficiente como para que los miembros que no hayan creado la incidencia puedan comprenderla y/o reproducirla.
Cuando una incidencia esté relacionada con un _commit_, se deberá referenciar al mismo dentro de la propia incidencia usando el siguiente formato: "Vinculado al _commit_ _commitSHA_", donde _commitSHA_ hace referencia a la función SHA-1 aplicada sobre el _commit_.
En el caso de que la incidencia informe sobre un _bug_, este campo deberá incluir los pasos necesarios para reproducir el problema, la salida esperada y la obtenida y cualquier información adicional que sea de ayuda. <sup>1</sup>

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

* Un _commit_ debe contener tan solo cambios referentes a una única incidencia.
* ~~Deberá realizarse un _commit_ cuando la incidencia relacionada se encuentre en estado Arreglado~~
* Los mensajes de los _commit_ deben ser al mismo tiempo cortos y descriptivos. Además, se deberá seguir la plantilla propuesta más abajo.
* Los _commits_ deberán realizarse a la rama a la que la _issue_ haga referencia y nunca sobre la _master_. En cuanto a la rama _develop_, solo estará permitido realizar un _commit_ tras un _merge_ con el objetivo de fusionar los cambios efectivamente o si una _issue_ referenciase a esta rama.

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
 
(Optativo) _Pie:_ Indicar las incidencias que se cierran con la realización del _commit_ usando el prefijo "Closes" y el número de la incidencia (precedidos por "#"). En caso de referenciar a más de unareplicarla en el repositorio en común con los demás coordinadores.

#### Plantilla de incidencias externas
__[EXT] - _Título:___  Debe ser conciso y expresar la idea general de la incidencia en aproximadamente una línea. En su redacción, se seguirá el siguiente orden de preferencia: participios, infinitivos y sustantivos.

__Descripción:__ Debe contar con un nivel de detalle suficiente como para que los miembros que no hayan creado la incidencia puedan comprenderla y/o reproducirla.
Cuando una incidencia esté relacionada con un _commit_, se deberá referenciar al mismo dentro de la propia incidencia usando el siguiente formato: "Vinculado al _commit_ _commitSHA_", donde _commitSHA_ hace referencia a la función SHA-1 aplicada sobre el _commit_.
En el caso de que la incidencia informe sobre un _bug_, este campo deberá incluir los pasos necesarios para reproducir el problema, la salida esperada y la obtenida y cualquier información adicional que sea de ayuda. <sup>1</sup>

 \* _Línea en blanco_\*
 
__Subsistema:__ Se indica el subsistema relacionado con la incidencia.
<hr>

Es importante denotar que la palabra ___Título___ no debe aparecer en la propia incidencia, solo el contenido al que esta hace alusión. Sin embargo, en el caso de la __Descripción__ y el __Subsistema__, deberán aparecer tanto estas dos palabras clave (estiladas en __negrita__) como el contenido indicado más arriba. La etiqueta __[EXT]__ aparecerá explícitamente precediendo al ___Título___ para manifestar que se trata de una incidencia externa.

<sup>1</sup> _Cómo informar de un bug,_ [Tema 2: Gestión de incidencias](https://hdvirtual.us.es/discovirt/index.php/s/rp2o6K9ZRge3RXT#pdfviewer) (Diapositiva 25)

<u>Hacia nuestro subsistema</u>

Cuando otro equipo de desarrollo encuentre una incidencia, esta se comunicará al coordinador del equipo mediante el sistema de gestión de incidencias del repositorio en común con el resto de coordinadores.

El coordinador será entonces el encargado de aceptar la incidencia y crearla en nuestro propio sistema.  Primeramente, debe informar al resto del equipo y será solo entonces cuando podrá proceder a la creación de la incidencia en la herramienta de gestión. El miembro del equipo que crea la incidencia es conocido internamente en el proceso de gestión de la misma como el __Creador__. 

La incidencia será una copia de la existente en el repositorio compartido, a la que se le aplicarán algunos cambios. Para una mejor identificación, se le agregará al título el prefijo __[EXT]__, seguido de un guión y estilado en __negrita__. En la descripción se añadirá el enlace _"[Incidencia replicada del repositorio Decide-Ganímedes]()"_, desde el cual se podrá acceder a la incidencia original y seguir así los cambios y comentarios allí expresados. Por último, al final de la descripción se añadirá el campo "__Rama:__", que hará referencia a la rama o ramas relacionadas con la incidencia externa.

Durante la creación de la incidencia, esta debe asignarse a una persona. En nuestro contexto, el __Creador__ se la asignará al responsable de la iteración funcional a la que pertenece la incidencia. Sin embargo, si la incidencia que se quiere crear es de carácter general y, por lo tanto, no pertenece a ninguna iteración funcional, se le asignará al coordinador del equipo. La persona a la cual el __Creador__ asigna la incidencia tomará el rol de __Responsable__ de la misma. Una vez asignada y creada la incidencia, automáticamente pasará a estar en el estado ``Nuevo``.

Como norma general, internamente se seguirá el proceso propio de gestión de incidencias. Así, será totalmente posible que la copia de esta incidencia evolucione de forma independiente a la original. Las actualizaciones de la incidencia original en el repositorio común se llevarán a cabo por el coordinador del equipo, no teniendo estas que estar necesariamente ligadas a los cambios internos.

## Gestión del Código Fuente
>Se explicarán los procesos, técnicas y herramientas para la gestión del código del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

>-   Guía de cómo y cuándo hacer  _commits_: de enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
>-   _Usage model_  del repositorio: ¿cómo se gestiona el repositorio?

Con carácter general,  el repositorio contendrá las pruebas, documentos, ficheros de configuración y cualquier otro archivo de interés para el proyecto. Con el objetivo de evitar la redundancia y optimizar el espacio, los binarios, ficheros de carácter temporal o generables a partir de otros elementos ya existentes, quedarán excluidos del mismo.

### Usage Model

#### Gestión de ramas
En el repositorio existirán tres ramas de principal importancia:

 - ___master___: Rama en la que se encuentra todo el código desplegable que haya superado las pruebas tanto específicas como de integración si las hubiera.  Solo el coordinador tendrá permiso para poder hacer _commit_ en esta rama.
 - ___develop___: Rama común a todos los miembros que agrupa el conjunto de iteraciones funcionales a desarrollar. En ella se realizarán las pruebas de integración y específicas previo paso a la rama _master_. Todos los miembros podrán hacer _commit_ en esta rama.
 - ___stage___: Rama intermedia entre nuestro repositorio y el compartido con el resto de subsistemas. Tiene como objetivo principal facilitar la sincronización entre ambos. Solo el coordinador está autorizado para realizar operaciones sobre esta rama.
 
Además de las mencionadas anteriormente, existirá una rama por cada iteración funcional que se desee realizar. Dichas ramas contendrán los cambios de la iteración funcional a la que hagan referencia y deberán ser creadas mediante un _branch_ a partir de la ___develop___. Como todos los miembros pueden contribuir en los diferentes aspectos del proyecto, no habrá restricciones respecto a la realización de _commit_ en estas ramas.

#### Política de realización de _merge_

Cualquier miembro del equipo que quiera realizar _merge_ deberá notificar previamente al resto del equipo, y deberá ajustarse a las condiciones definidas a continuación:

<u>Ramas de acceso no restringido</u>

Generalmente, se realizará _merge_ desde una rama de funcionalidad a la rama ___develop___ únicamente cuando la iteración funcional a la que esta hace referencia haya sido implementada con éxito. No obstante, existen ciertas excepciones a la anterior regla:

 1. Un miembro del equipo necesita una funcionalidad implementada de una iteración funcional no completada.
 2. El coordinador requiere realizar un _merge_ con el repositorio en común, con el objetivo de sincronizar cambios de otros subsistemas.
 
En ambos casos, se deberá comprobar con anterioridad que no existen errores que impidan la compilación y/o ejecución del código. 

Respecto a la realización de _merge_ desde la rama ___develop___ a las funcionales, los miembros podrán traer los cambios siempre y cuando se requiera de una funcionalidad existente en esta última.

<u>Ramas de acceso restringido</u>

La realización de operaciones en las que intervengan las ramas ___master___ y/o ___stage___ son competencia única del coordinador del equipo.

El flujo de realización de _merge_ entre las ramas ___master___ y ___develop___ solamente deberá ocurrir cuando los tests hayan sido superados en la rama origen. Esto es, sin importar el sentido de realización de la operación, se deberán superar todos los tests tanto específicos como de integración si los hubiese. Es más, cualquier _merge_ hacia la rama ___master___ deberá haber sido testeado previa consolidación del mismo. 

Con respecto a la rama ___stage___, esta restricción no será de obligado cumplimiento, pudiéndose encontrar en ella contenido sin verificar. Hacia esta rama se podrán traer cambios desde cualquiera de las principales o el repositorio compartido siempre que el coordinador lo considere necesario.

~~Al hacer referencia a una iteración funcional, las ramas del repositorio serán cerradas cuando esta se considere implementada. Es decir, se procederá al cierre de una rama previo _merge_ con la principal cuando las _issues_ relacionadas (que hacen referencia a la funcionalidad) se encuentren en el estado ``Verificado`` y ``Cerrado``.~~

#### Realización de _commit_

La operación _commit_ debe cumplir para con las siguientes normas:

* Un _commit_ debería contener tan solo cambios referentes a una única _issue_. Sin embargo, es posible referenciar a más de una cuando una misma funcionalidad afecte a diferentes _issues_.
* Los mensajes de los _commit_ deben ser al mismo tiempo cortos y descriptivos. Además, se deberá seguir la plantilla propuesta más abajo.
* Deberá realizarse a la rama a la que la _issue_ haga referencia y nunca sobre la ___master___. En cuanto a la rama ___develop___, solo estará permitido realizar _commit_ tras un _merge_ o si una _issue_ referenciase a esta rama.

#### Plantilla para la realización de _commit_  <sup>1, 2</sup>
_\<Tipo\> Título:_ Debe ser conciso y expresar la idea general de la incidencia en aproximadamente una línea. En su redacción, se seguirá el siguiente orden de preferencia: participios, infinitivos y sustantivos. El campo tipo hará referencia a uno de los siguientes valores:

 - __feat:__ Nueva funcionalidad.
 - __fix:__ Se ha arreglado un bug.
 - __docs:__ Cambios en la documentación.
 - __style:__ Formateo, falta de `;`, etc. Sin cambios en el código.
 - __refactor:__ Refactorización aplicada al código.
 - __test:__ Añadir nuevos tests, refactorizar los existentes. Sin cambios en el código en producción.
 - __chore:__ Actualización de tareas generales. Sin cambios en el código.

_Descripción:_ Debe contar con un nivel de detalle suficiente como para que los demás miembros puedan comprender el cambio realizado. Cuando un _commit_ esté relacionado con una _issue_ abierta, se deberá seguir la siguiente plantilla para referenciarla: "Vinculado a la incidencia #_codigo_", donde _codigo_ se corresponde con el identificador de la incidencia dentro del sistema. 

 \* _Línea en blanco_\*
 
(Optativo) _Pie:_ Indicar las _issues_ que se cierran con la realización del _commit_ usando el prefijo "Closes" y el número de la incidencia (precedido por "#"). En caso de referenciar a más de una, se separarán sus números con comas.
<hr>

Es importante denotar que las palabras clave _Tipo, Título, Descripción y Pie_ no deben aparecer en un mensaje real de _commit_. El único propósito de las mismas es el de clarificar los apartados que se deben redactar y el contenido de los mismos.

<sup>1</sup> Esta plantilla es una versión adaptada de la que se puede encontrar en la sección _¿Cómo y cuándo hacer commit?_ del [Tema 3: Gestión del código fuente](https://hdvirtual.us.es/discovirt/index.php/s/x4R65cEHdeHrJoj#pdfviewer) (Diapositiva 57)
<sup>2</sup> Esta plantilla contiene elementos adaptados de la guía [_Karma - Git Commit Msg_](http://karma-runner.github.io/0.10/dev/git-commit-msg.html)

## Gestión de la construcción e integración continua  - x
>Se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

>-   Proceso de integración continua que usa
>-   Herramientas está usando para dar soporte a ese proceso

Para la identificación de la versión del programa en ejecución, se establecerá un _footer_ donde se indicará la versión. Los _releases_ se pondrán bajo el sistema de control de versiones que ofrece _GitHub_; y por cada _release_ se subirá a este, donde se mantendrá para su uso.

Para la gestión de las librerías externas basadas en _Python_, se utilizará el instalador de paquetes _pip_, el cual dispone de un soporte nativo de control de versiones. Además, se utilizará VirtualEnv para aislar el entorno de desarrollo de la instalación local de _Python_ en el sistema; y para proveer a todos los desarrolladores con un entorno común. 
Para librerías que no pertenezcan a python (_p.e. materializecss, chart.js_) se recurrirá a su descarga mediante la página de releases en su repositorio de _GitHub_. Estos componentes no basados en _Python_ se proveerán ya en la propia _release_ de Visualización. Sin embargo, los componentes basados en _Python_ tendrán que ser instalados manualmente por el usuario. Todo este proceso se podría automatizar en un futuro.

_Python_, al tratarse de un lenguaje interpretado, no hará falta la realización de la etapa de compilación. Sin embargo, la generación de _releases_ y/o su comprobación, se hará de forma local en el equipo del coordinador.

Se va a seguir un modelo de integracion denominado _sandwich_, en el que se conectan elementos de la interfaz gráfica con otros de las capas inferiores. Esto quiere decir que no hay necesidad de esperar a que las capas inferiores estén completamente finalizadas para poder comenzar con los cambios de las superiores. Esto nos proporciona una gran flexibilidad. Además, debido al carácter distribuido del proyecto, también seguimos ciertas características de la integración incremental. Entre ellas, destacamos la creación de un esqueleto funcional mediante el uso de los métodos _stub_.también seguimos 

Cuando un miembro termine de realizar un cambio referente a una iteración funcional y proceda a sincronizar los mismos con el repositorio en remoto, el sistema de integración continua se encargará de examinar el código y correr los tests para verificar su corrección. Esto se hará en todas las ramas para asegurar la corrección de todas ellas ya que es muy probable que cada una cuente con cambios muy distintos. De esta corrección depende la correcta integración entre ramas y repositorios. Si el sistema de integración continua detectara un fallo en los últimos cambios sincronizados el autor de los mismos deberá de proceder a su arreglo y tendrá que volver a sincronizar los cambios hasta que pasen los tests. 

#### Automatización de pruebas

Para la automatización de los tests se va a utilizar el framework REST de Django que proporciona la utilidad para generar _test cases_ y la comprobación de estos.

 
## Gestión de liberaciones, despliegue y entregas - x/2
>Se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

>-   Proceso definido para las liberaciones
>-   Proceso definido para el despliegue
>-   Proceso definido para las entregas
>-   Política de nombrado e identificación de los entregables.

El nombrado de los _entregables_ de nuestro proyecto seguirá una estrategia consistente en secuencias. Concretamente, se utilizará un nombrado basado en la importancia del cambio. Para ello, se seguirá el formato `Ganimedes_Visualizacion-X.Y.Z` donde:

- X denota cambios sustanciales en funcionalidad.
- Y denota cambios menores en funcionalidad.
- Z denota cambios menores que no afectan a ninguna funcionalidad.

La realización de _releases_ vendrá marcada por el calendario propio de entregas de la asignatura. Para asegurar que el código que se incluye es correcto y completo en cuanto a funcionalidad, se usará la rama _master_ para la generación de los archivos. Recordemos que esta rama contiene todo el código potencialmente desplegable que ha superado las pruebas tanto específicas como de integración. 

En el entorno de producción se desplegarán exclusivamente estas _releases_, que se han originado a partir de la rama _master_. 

#### Licencia
Debido a las condiciones de la actual licencia de Decide, se ha decidido continuar con  la a, GNU Affero General Public License v3.0. Los componentes que hemos usado para el desarrollo de ciertas funcionalidades (como son Chart.js y MaterializeCSS) están licenciados bajo MIT. Esta licencia es de carácter permisivo y nos permite la transformación a la licencia AGPLv3 que usaremos en todo el proyectoilmente los mismos bajo la licencia común AGPLv3. 

## Mapa de Herramientas  - x

>Se dará un esquema de cómo se conectan las herramientas que se usan en el proyecto, qué relaciones tienen o qué relaciones propondría añadir. No olvide explicar bien el mapa de herramientas. Se trata del mapa de herramientas de gestión de la configuración. El mapa de herramientas que se usen para el desarrollo (como bases de datos u otros) no es necesario que aparezca aquí.

## Ejercicio de Propuesta de Cambio  - x

>Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

## Conclusiones y trabajo futuro  - x

>Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega