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