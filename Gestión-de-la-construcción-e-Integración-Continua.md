El repositorio dispone de un Sistema de Integración continua (Travis CI) configurado de tal manera que, cuando un miembro termine de realizar un cambio referente a una iteración funcional, se proceda a la ejecución de los tests para verificar su corrección. Esta comprobación se realiza en todas las ramas, pues de su corrección depende la correcta integración entre ellas y con los repositorios. 

Si tras la sincronización de los nuevos cambios con el repositorio remoto  el sistema de CI detectara un fallo, el autor de los mismos deberá proceder a su subsanación. Este proceso se repetirá hasta que los tests no reporten problemas. Un ejemplo de ello puede ser encontrado en la _Figura 1_.

![](https://github.com/joancafom/PracticasEGC/blob/master/images/GCIC/ci_fallo.png?raw=true)
_Figura 1: Subsanación de un error detectado por el CI agent_

Con respecto a la construcción de programas escritos en _Python_, al tratarse de un lenguaje interpretado, no hará falta la realización de la etapa de compilación. Se evita así el problemas derivados de los binarios u/y objetos producto del enlazado que otros lenguajes presentan.

#### Gestión de Dependencias

Durante la construcción es habitual encontrarnos con los problemas derivados de las dependencias, es decir, el software sobre el que nos apoyamos para el correcto funcionamiento de nuestra aplicación. Para enfrentarnos a ellos vamos a seguir las siguientes estrategias:

- <u>Bibliotecas externas basadas en _Python_:</u>
 Las dependencias necesarias estarán listadas en un archivo denominado _requirements.txt_, junto a su versión. Se utilizará el instalador de paquetes _pip_, que dispone de soporte nativo de control e identificación de versiones. Además, se utilizará la herramienta _VirtualEnv_ para aislar el entorno de desarrollo de la instalación local de _Python_ en el sistema. 

- <u>Bibliotecas externas NO basadas en _Python_:</u> (_p.e. materializecss, chart.js_) 
Se proveerán en la propia _release_ para una mayor comodidad. Para ello, se procede a la descarga mediante su propia página de _releases_ y se incorporan en nuestro repositorio.  

#### Versionado e identificación

La construcción de software lleva consigo la generación de varias versiones de una aplicación. Dentro de este marco, es muy importante la capacidad de distinguirlas, pues las diferentes versiones pueden implementar distintas funcionalidades. De no ser así la trazabilidad hacia ellas o la creación de incidencias relacionadas puede volverse un tema realmente difícil. 

Desde el equipo de Decide-Ganímedes hemos acordado una identificación uniforme de la aplicación que se encuentra en ejecución, que enlaza con la lista de las diferentes _releases_ realizadas hasta la fecha. 

Como se muestra en la _Figura 2_, esta información aparece en el _footer_ de cualquiera de las páginas y se constituye siguiendo el siguiente formato: `vMX-YYYY`, donde `X` se corresponde con el _milestone_ al que la entrega hace relación e `YYYY` al año en el que se desarrolla el mismo.

![](https://github.com/joancafom/PracticasEGC/blob/master/images/GCIC/footer_version.png?raw=true)
_Figura 2: Footer de la plataforma_

Las _releases_ por su parte se pondrán bajo el sistema de control de versiones que ofrece _GitHub_, y que permite tener un directorio con el histórico de las mismas y su código asociado. Así, la versión desplegada en la web y que actualmente se encuentra en ejecución corresponde con la más reciente de las _releases_ que aparecen en el listado. Se puede acceder a él mediante el siguiente [enlace](https://github.com/joancafom/decide-ganimedes-visualizacion/releases).

#### Modelo de integración

Se va a seguir un modelo de integración denominado _sandwich_, en el que se conectan elementos de la interfaz gráfica con otros de las capas inferiores. Esto quiere decir que no hay necesidad de esperar a que las capas inferiores estén completamente finalizadas para poder comenzar con los cambios de las superiores. En un proyecto de carácter distribuido como este, esto es capaz de proporcionarnos una gran flexibilidad. No obstante, también incorporamos ciertas características de la integración incremental, como lo es la creación de un esqueleto funcional mediante el uso de los métodos _stub_.

#### Automatización de pruebas

Para la automatización de los tests se va a seguir usando el framework por defecto de Django que el proyecto traía consigo. Mediante esta utilidad es posible generar de forma sencilla y rápida diversos _test cases_ así como su comprobación. En la _Figura 3_ podemos observar la salida del agente CI tras la realización correcta de los tests de comprobación.

![](https://github.com/joancafom/PracticasEGC/blob/093038b987e7293013eba4681d058c3277e06b75/images/GCIC/test_django.png?raw=true)
_Figura 3: Ejecución automática de las pruebas_