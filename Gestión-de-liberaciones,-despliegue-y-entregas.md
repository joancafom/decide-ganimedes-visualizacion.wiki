>Se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

>-   Proceso definido para las liberaciones
>-   Proceso definido para el despliegue
>-   Proceso definido para las entregas
>-   Política de nombrado e identificación de los entregables.

### Proceso para las liberaciones y entregas

La realización de _releases_ vendrá marcada por el calendario propio de entregas de la asignatura. El equipo se encargará de desarrollar sus cambios hasta que la fecha del _milestone_ sea cercana y, entonces, el coordinador requerirá a los integrantes la puesta en común de cambios en la rama _develop_. Acto seguido, el coordinador podrá decidir si fusionar los cambios con aquellos presentes en el repositorio compartido con el resto de subsistemas. Este paso garantiza la puesta al día de las demás partes de Decide-Ganimedes, pero indirectamente podría introducir conflictos indeseados dada la cercanía del _milestone_. Es por ello por lo que el coordinador valorará los mismos y procederá de la mejor forma que considere.

Para asegurar que el código que se incluye es correcto y completo en cuanto a funcionalidad, se usará la rama _master_ para la generación de los archivos. Recordemos que esta rama contiene todo el código potencialmente desplegable que ha superado las pruebas tanto específicas como de integración. Es por ello que el siguiente paso a realizar sea volcar el contenido de la rama _develop_ sobre esta para actualizarla con los nuevos cambios.

Las liberaciones están automatizadas usando aprovechando para ello el sistema de integración continua. Recordemos que cuando el CI detecta un cambio sobre cualquier rama este lanza los tests para verificar la corrección de los mismos. 

En concreto, para la automatización usando _Travis CI_, se hace uso de las _Variables de Entorno_ que este nos brinda. Estas son sólo unos parámetros con ciertos valores que intervendrán en la ejecución del fichero de configuración _.travis.yml_, pudiendo modificar su flujo. Cabe destacar que todos los grupos de Decide-Ganimedes utilizamos las mismas variables ya que establecimos un proceso de gestión de liberaciones común.

![enter image description here](https://github.com/joancafom/PracticasEGC/blob/master/images/EGLDE/var_travis.png?raw=true)

La lista de variables y sus funcionalidades son las siguientes:

- **DEPLOY_TRAVIS**: Booleano (1 ó 0). Indica si queremos que _Travis CI_ realice la _release_ tras comprobar los tests.
- **EMAIL_TRAVIS**: String. Email de la persona que aparece como autor del despliegue. 
- **MILESTONE_TRAVIS**: Integer. Indica el número de _milestone_ actual. Se usa para generar el nombre de la _release_ tras como se indica en [Versionado e identificación.](https://github.com/joancafom/decide-ganimedes-visualizacion/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-Integraci%C3%B3n-Continua#versionado-e-identificaci%C3%B3n)
- **NOMBRE_ZIP**: String. Nombre del fichero generado con los datos comprimidos de la rama.
- **RAMA_TRAVIS**: String. _Travis CI_ únicamente realiza el despliegue si el nombre de la rama actual coincide con esta variable.
- **TOKEN_TRAVIS**: String. Token de autenticación necesario para realizar cambios sobre _GitHub_
- **USER_TRAVIS**: String. Usuario de la persona que aparece como autor del despliegue. 

Si los parámetros son los correctos y previa verificación de los tests, el sistema procede automáticamente a generar un archivo comprimido con los ficheros que se encuentran en la rama especificada por el coordinador en la variable __RAMA_TRAVIS__. Este archivo, con el resto de la configuración, es usado para generar la _release_ y publicarla en _GitHub_.

### Proceso para el despliegue

Siguiendo el esquema del protocolo de liberaciones, el servidor de aplicaciones está también automatizado de tal manera que, de cumplirse los requisitos necesarios, despliegue los cambios que existen en la rama _master_.

Tras la ejecución de los test de comprobación del sistema de integración continua, _Heroku_ comprueba una serie de parámetros que intervienen en el fichero _Procfile_ y _settings.py_ del repositorio. Estos parámetros son: 

- **HEROKU**: Booleano (1 ó 0). Indica si queremos que el servidor de aplicaciones despliegue los cambios que están en la rama.
- **REPO_NAME**: String. Nombre de la URL del subsistema a desplegar. 

Cabe destacar que todos los grupos de Decide-Ganimedes utilizamos los mismos parámetros ya que establecimos un proceso de despliegue en común.

Si los parámetros son los correctos y previa verificación de los tests, el sistema procede automáticamente al despliegue de la aplicación definida por los ficheros que se encuentran en la rama especificada, que en nuestro caso es la _master_.

### Política de nombrado e identificación de los entregables

Cada módulo perteneciente al equipo de Decide-Ganímedes comenzó con una estrategia de nombrado particular. Tras una reunión entre los coordinadores, se llegó al acuerdo e establecer una política de nombrado común que permitiera así facilitar la identificación de los entregables. Concretamente se acordó el uso de una estrategia de nombrado consistente en secuencias y la importancia del cambio. Para ello, se deberá seguir el siguiente formato `vX.0.Z-YYYY`, donde:

- X denota el _milestone_ al que el entregable hace referencia. Por norma general, en un nuevo _milestone_ es muy posible que los cambios sean sustanciales en funcionalidad.
- Z denota cambios de carácter medio o menor en funcionalidad.
- YYYY hace referencia al año actual.

![enter image description here](https://github.com/joancafom/PracticasEGC/blob/4f98a702816d39a28664118b8fbc90ab2c4b7bac/images/EGLDE/releases.png?raw=true)

Las _releases_ se pondrán bajo el sistema de control de versiones que ofrece _GitHub_, y que permite tener un directorio con el histórico de las mismas y su código asociado. Por su parte, la versión desplegada en la web y que actualmente se encuentra en ejecución corresponde con la más reciente de las _releases_ que aparecen en el listado. Se puede acceder a él mediante el siguiente [enlace](https://github.com/joancafom/decide-ganimedes-visualizacion/releases).

### Licencia
Debido a las condiciones de licencia del proyecto heredado, se ha decidido continuar con la misma licencia. En concreto, hablamos de la _GNU Affero General Public License v3.0_, que garantiza que cualquier modificación aplicada al código deba ser publicada y relicenciada usando la misma. 

Con respecto a los componentes que hemos usado para el desarrollo de ciertas funcionalidades en nuestro módulo (como son _Chart.js_ para los gráficos y _MaterializeCSS_ para el estilado general) están licenciados bajo _MIT_. Esta licencia es de carácter permisivo y nos permite la transformación a la licencia _AGPLv3_ sin presentar ningún inconveniente.