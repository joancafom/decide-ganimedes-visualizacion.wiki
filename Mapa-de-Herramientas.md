>Se dará un esquema de cómo se conectan las herramientas que se usan en el proyecto, qué relaciones tienen o qué relaciones propondría añadir. No olvide explicar bien el mapa de herramientas. Se trata del mapa de herramientas de gestión de la configuración. El mapa de herramientas que se usen para el desarrollo (como bases de datos u otros) no es necesario que aparezca aquí.

![Mapa de herramientas](https://i.ibb.co/QKsvhnS/Mapa-de-herramientas-EGC.png)

Para el desarrollo del módulo de Visualización se ha optado por las siguientes herramientas:

* GitHub
* Git
* Visual Studio Code
* Travis
* Heroku

Como se puede apreciar en la imagen, dos de las herramientas más importantes que se han utilizado en el desarrollo han sido las herramientas de [gestión del cambio](https://github.com/joancafom/decide-ganimedes-visualizacion/wiki/Ejercicio-de-Propuesta-de-Cambio) y [gestión del código fuente](https://github.com/joancafom/decide-ganimedes-visualizacion/wiki/Gesti%C3%B3n-del-C%C3%B3digo-Fuente), para los cuales se han empleado GitHub, que proporciona diversas herramientas útiles a la hora de llevar a cabo la gestión de un proyecto; y Git, para trabajar en un repositorio compartido de forma remota.

La gestión de la [integración continua](https://github.com/joancafom/decide-ganimedes-visualizacion/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-Integraci%C3%B3n-Continua) se puede llevar a cabo gracias a la herramienta de [Travis](https://travis-ci.com/), ya que esta proporciona una serie de configuraciones que vuelve esta tarea muy sencilla. Travis pasa una serie de tests que el usuario especifica en un fichero de configuración llamado travis.yml, situado en la raíz del proyecto.

La herramienta [Heroku](https://www.heroku.com/), al igual que Travis, nos permite manejar aspectos del proyecto a los que GitHub no alcanza. En este caso se trata de la [gestión de despliegue](https://github.com/joancafom/decide-ganimedes-visualizacion/wiki/Gesti%C3%B3n-de-liberaciones,-despliegue-y-entregas). Mediante una serie de parámetros y configuraciones, Heroku realiza una serie de comprobaciones, y si se cumplen ciertas condiciones, este despliega versiones del proyecto on-line de manera automatizada.

El IDE utilizado para desarrollar es [Visual Studio Code](https://code.visualstudio.com/), una herramienta fácil de utilizar y agradable a la vista. VSCode, desarrollado por Microsoft, nos facilita la implementación de cambios gracias a funciones como Debugging o Git, además de poderse instalar de manera sencilla extensiones para facilitar más todavía la gestión del código.