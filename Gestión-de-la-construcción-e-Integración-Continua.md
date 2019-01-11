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