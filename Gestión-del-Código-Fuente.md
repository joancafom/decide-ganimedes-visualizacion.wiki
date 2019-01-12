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

* ##### Ramas de acceso no restringido

Generalmente, se realizará _merge_ desde una rama de funcionalidad a la rama ___develop___ únicamente cuando la iteración funcional a la que esta hace referencia haya sido implementada con éxito. No obstante, existen ciertas excepciones a la anterior regla:

 1. Un miembro del equipo necesita una funcionalidad implementada de una iteración funcional no completada.
 2. El coordinador requiere realizar un _merge_ con el repositorio en común, con el objetivo de sincronizar cambios de otros subsistemas.
 
En ambos casos, se deberá comprobar con anterioridad que no existen errores que impidan la compilación y/o ejecución del código. 

Respecto a la realización de _merge_ desde la rama ___develop___ a las funcionales, los miembros podrán traer los cambios siempre y cuando se requiera de una funcionalidad existente en esta última.

* ##### Ramas de acceso restringido

La realización de operaciones en las que intervengan las ramas ___master___ y/o ___stage___ son competencia única del coordinador del equipo.

El flujo de realización de _merge_ entre las ramas ___master___ y ___develop___ solamente deberá ocurrir cuando los tests hayan sido superados en la rama origen. Esto es, sin importar el sentido de realización de la operación, se deberán superar todos los tests tanto específicos como de integración si los hubiese. Es más, cualquier _merge_ hacia la rama ___master___ deberá haber sido testeado previa consolidación del mismo. 

Con respecto a la rama ___stage___, esta restricción no será de obligado cumplimiento, pudiéndose encontrar en ella contenido sin verificar. Hacia esta rama se podrán traer cambios desde cualquiera de las principales o el repositorio compartido siempre que el coordinador lo considere necesario.

### Guía de los commits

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

Ejemplo 1: [<feat> Exportación de resultados a JSON](https://github.com/joancafom/decide-ganimedes-visualizacion/commit/e01fd7f0c1286574c53ffcf62b2d34936b219ceb)

Ejemplo 2: [<fix> Cómputo distribución etaria](https://github.com/joancafom/decide-ganimedes-visualizacion/commit/1fcf381c8c8ddd18619121f8e34b7fd473648772)

Ejemplo 3: [<style> Cambiado el color del estilado de votaciones on going](https://github.com/joancafom/decide-ganimedes-visualizacion/commit/894830212411fda118993890b86d369f431b7492)

<hr>

Es importante denotar que las palabras clave _Tipo, Título, Descripción y Pie_ no deben aparecer en un mensaje real de _commit_. El único propósito de las mismas es el de clarificar los apartados que se deben redactar y el contenido de los mismos.


<sup>1</sup> Esta plantilla es una versión adaptada de la que se puede encontrar en la sección _¿Cómo y cuándo hacer commit?_ del [Tema 3: Gestión del código fuente](https://hdvirtual.us.es/discovirt/index.php/s/x4R65cEHdeHrJoj#pdfviewer) (Diapositiva 57)
<sup>2</sup> Esta plantilla contiene elementos adaptados de la guía [_Karma - Git Commit Msg_](http://karma-runner.github.io/0.10/dev/git-commit-msg.html)