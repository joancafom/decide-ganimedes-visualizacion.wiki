## Gestión de incidencias

### Etiquetas: prioridades y tipos
Se establecerán diferentes tipos de etiquetas con el objetivo de categorizar las incidencias y tener un acceso más rápido y ordenado a las mismas. 
Dependiendo del ámbito al que la etiqueta haga referencia, diferenciaremos dos clases:

* __Etiquetas de prioridad__ 
	 Designan la importancia o precedencia de una incidencia respecto a otra.
	 `prioridad:crítica` `prioridad:alta` `prioridad:media` `prioridad:baja` 

* __Etiquetas de tipología de incidencia__
	Clasifican la incidencia según el contenido principal de la misma.
	`bug` `ayuda` `mejora` `duplicado` `inválido` `wontfix` `pregunta`

Para la gestión de incidencias se usará la [herramienta de tracking](https://github.com/Eddydpyl/decide-ganimedes/issues) que provee la plataforma GitHub.

### Estado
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

#### Cambio de una incidencia a `wontfix`

Un caso específico de Gestión de las Incidencias es aquel en el que una incidencia ya creada y etiquetada pasa a considerarse una incidencia que no se llevará a cabo. Solo las incidencias que estén en estado ``Nuevo``, ``Aceptado`` o ``Comenzado`` podrán ser cambiadas a `wontfix`. El protocolo a seguir para realizar este cambio es el siguiente:

- La persona que tiene la última palabra a la hora de decidir el cambio de una incidencia a `wontfix` es el __Responsable__ de la misma. Por tanto, si el __Creador__ o el __Encargado__ de una incidencia consideran que esta debe cambiarse a `wontfix`, deberá comunicárselo a su responsable que será quien tome la decisión.
- El __Responsable__ dejará constancia de los motivos del cambio a `wontfix` en el _log_ de la incidencia mediante un comentario que seguirá el siguiente formato: "__[WontFix]__ _Motivos_", donde _Motivos_ se sustituirá por una explicación suficiente de los motivos por los que la incidencia no se llevará a cabo.
- Seguidamente, el __Responsable__ eliminará todas las etiquetas de la incidencia relativas a su prioridad y sustituirá la etiqueta de tipología por `wontfix`.
- Por último, el __Responsable__ cambiará el estado de la incidencia directamente a ``Cerrado`` sin pasar por los estados intermedios, independientemente del estado en el que se encontrase.

<hr>

Un buen ejemplo de este proceso podría ser la incidencia [Desarrollar fichero CSS padre](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/12). En ella se puede apreciar con claridad varios pasos de los descritos arriba como, por ejemplo, el proceso de estado ``Verificado`` a ``Reprobada``, donde el __Verificador__ de la incidencia explica detalladamente por qué esta incidencia ha sido rechazada.

<hr>

#### Gestión de incidencias externas

##### Hacia otro subsistema

Cualquier miembro del equipo puede crear una nueva incidencia relacionada con otro subsistema. En primer lugar, la persona que desee crear una incidencia debe informar al resto del equipo. Será solo entonces cuando podrá proceder a la creación de la incidencia en la herramienta de gestión. El miembro del equipo que crea la incidencia es conocido internamente en el proceso de gestión de la misma como el __Creador__.

Durante la creación de la incidencia, esta debe asignarse a una persona. En nuestro contexto, el __Creador__ se la asignará al coordinador del equipo. La persona a la cual el __Creador__ asigna la incidencia tomará internamente el rol de __Responsable__ de la misma. Una vez asignada y creada la incidencia, automáticamente pasará a estar en el estado ``Nuevo``.

El __Responsable__ se encargará de comunicar la incidencia al subsistema con el que está relacionada y posteriormente replicarla en el repositorio en común con los demás coordinadores.

### Plantilla de incidencias externas
__[EXT] - _Título:___  Debe ser conciso y expresar la idea general de la incidencia en aproximadamente una línea. En su redacción, se seguirá el siguiente orden de preferencia: participios, infinitivos y sustantivos.

__Descripción:__ Debe contar con un nivel de detalle suficiente como para que los miembros que no hayan creado la incidencia puedan comprenderla y/o reproducirla.
Cuando una incidencia esté relacionada con un _commit_, se deberá referenciar al mismo dentro de la propia incidencia usando el siguiente formato: "Vinculado al _commit_ _commitSHA_", donde _commitSHA_ hace referencia a la función SHA-1 aplicada sobre el _commit_.
En el caso de que la incidencia informe sobre un _bug_, este campo deberá incluir los pasos necesarios para reproducir el problema, la salida esperada y la obtenida y cualquier información adicional que sea de ayuda. <sup>1</sup>

 \* _Línea en blanco_\*
 
__Subsistema:__ Se indica el subsistema relacionado con la incidencia.
<hr>

Es importante denotar que la palabra ___Título___ no debe aparecer en la propia incidencia, solo el contenido al que esta hace alusión. Sin embargo, en el caso de la __Descripción__ y el __Subsistema__, deberán aparecer tanto estas dos palabras clave (estiladas en __negrita__) como el contenido indicado más arriba. La etiqueta __[EXT]__ aparecerá explícitamente precediendo al ___Título___ para manifestar que se trata de una incidencia externa.

<sup>1</sup> _Cómo informar de un bug,_ [Tema 2: Gestión de incidencias](https://hdvirtual.us.es/discovirt/index.php/s/rp2o6K9ZRge3RXT#pdfviewer) (Diapositiva 25)

<hr>

Véase la incidencia [EXT - Recuento de votos en votaciones tipo Weight](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/46) para un claro ejemplo de una incidencia dirigida hacia otro subsistema.

<hr>

#### Hacia nuestro subsistema

Cuando otro equipo de desarrollo encuentre una incidencia, esta se comunicará al coordinador del equipo mediante el sistema de gestión de incidencias del repositorio en común con el resto de coordinadores.

El coordinador será entonces el encargado de aceptar la incidencia y crearla en nuestro propio sistema.  Primeramente, debe informar al resto del equipo y será solo entonces cuando podrá proceder a la creación de la incidencia en la herramienta de gestión. El miembro del equipo que crea la incidencia es conocido internamente en el proceso de gestión de la misma como el __Creador__. 

La incidencia será una copia de la existente en el repositorio compartido, a la que se le aplicarán algunos cambios. Para una mejor identificación, se le agregará al título el prefijo __[EXT]__, seguido de un guión y estilado en __negrita__. En la descripción se añadirá el enlace _"[Incidencia replicada del repositorio Decide-Ganímedes]()"_, desde el cual se podrá acceder a la incidencia original y seguir así los cambios y comentarios allí expresados. Por último, al final de la descripción se añadirá el campo "__Rama:__", que hará referencia a la rama o ramas relacionadas con la incidencia externa.

Durante la creación de la incidencia, esta debe asignarse a una persona. En nuestro contexto, el __Creador__ se la asignará al responsable de la iteración funcional a la que pertenece la incidencia. Sin embargo, si la incidencia que se quiere crear es de carácter general y, por lo tanto, no pertenece a ninguna iteración funcional, se le asignará al coordinador del equipo. La persona a la cual el __Creador__ asigna la incidencia tomará el rol de __Responsable__ de la misma. Una vez asignada y creada la incidencia, automáticamente pasará a estar en el estado ``Nuevo``.

Como norma general, internamente se seguirá el proceso propio de gestión de incidencias. Así, será totalmente posible que la copia de esta incidencia evolucione de forma independiente a la original. Las actualizaciones de la incidencia original en el repositorio común se llevarán a cabo por el coordinador del equipo, no teniendo estas que estar necesariamente ligadas a los cambios internos.

Véase la incidencia [[EXT] - Aplicar post-procesados](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/6) para un claro ejemplo de una incidencia dirigida hacia nuestro subsistema.