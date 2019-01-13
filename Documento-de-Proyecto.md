# Visualización G1  - 18/19 -
ID de Opera: [Grupo 12](http://opera.eii.us.es/egc/public/trabajo/ver/id/117) 
### Miembros

* [Bellido Cuesta, Jose Manuel](https://github.com/josembell)
* __[Carmona Fombella, Jose Antonio](https://github.com/joancafom)__
* [Martínez Figueroa, Pablo](https://github.com/pablomf97)
* [Montaño Aguilera, Antonio Manuel](https://github.com/Reloxed)
* [Viñas Ordóñez, Alicia](https://github.com/aliviaord)

### Resumen - x
> Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Un buen resumen contendrá el problema que se ha tratado, por qué es un problema importante, la solución que se ha planteado, por qué es una buena solución y algunas conclusiones del trabajo. No suele exceder los 600 caracteres.

Desde _Decide-Ganímedes-Visualización_ nos hemos enfrentado a la mejora de la visualización de resultados de votaciones de la plataforma _Decide_. Para ello, hemos añadido nuevas funcionalidades y mejorado algunas de las existentes. Estas funcionalidades potencian las posibilidades de éxito de esta plataforma ya que se centran en atraer a más personas al uso de la misma. Hemos desarrollado una representación gráfica de los resultados y mejorado su estética, hemos añadido un estudio estadístico de resultados para votaciones en curso y la posibilidad de su descarga en distintos formatos. Además, se ha añadido soporte para múltiples idiomas, permitiendo la internacionalización de la plataforma. Todo esto no hubiese sido posible sin la coordinación con los demás subsistemas de _Decide-Ganímedes_. 

### Introducción y contexto - x
>Se pondrá en contexto el proyecto elegido y los aspectos fundamentales para entender el resto del documento. La introducción es como un resumen ampliado.

El proyecto llevado a cabo se basa en una mejora de la parte de visualización de resultados de la plataforma _Decide_. Esto supone un reto ya que, además de incluir nuestras propias funcionalidades, para la correcta visualización de resultados se debe adaptar el visualizador a los cambios realizados en las votaciones por los demás subsistemas.
 
Desde _Decide-Ganimedes-Visualización_ decidimos aceptar este reto y ponernos a disposición de los demás subsistemas, manteniendo reuniones con ellos para adaptar todos sus cambios y peticiones. Paralelamente, durante el proyecto, llevamos a cabo nuestras propias mejoras añadiendo nuevas funcionalidades que lo hicieran más atractivo y que permitiesen expandir su público, las cuales a su vez deberíamos adaptar más adelante a los cambios realizados en los demás subsistemas.

Consideramos que la página de visualización de resultados es una de las más visitadas en general en lo que a una votación se refiere y, por tanto, estimamos de una gran importancia mejorar la forma en la que estos resultados se muestran. Para ello, recurrimos a un formato rápido y sencillo para comprender los resultados de una votación tan solo con un vistazo: las gráficas.

Tan importante como esto es la estética general de la plataforma. Si queremos que esta plataforma llegue a más público, debemos mejorarla para que visualmente sea atractiva y cómoda de navegar. Es por ello por lo que, entre todos los subsistemas, se creó un gremio de diseño encargado de esto.

De cara a la época en la que vivimos ahora, una época basada casi totalmente en datos que nos permiten un mejor entendimiento, decidimos añadir un estudio estadístico a las votaciones en curso. Esto es algo que, por ejemplo, se realiza siempre durante las elecciones. Vocales y representantes de la administración cada cierto tiempo van por cada mesa electoral preguntando por un dato de participación. En nuestro caso, el estudio estadístico realizado es mucho más detallado y rápido y se encuentra disponible en tiempo real.

Decidimos a su vez contar con una descarga directa en múltiples formatos tanto de los estudios estadísticos de las votaciones en curso como de sus resultados cuando estas se encuentran finalizadas. Desde nuestro punto de vista, esto fomentaría el uso de dichos datos para que desde otras plataformas se puedan realizar análisis más en profundidad sobre ellos, ya que se incluyen los formatos de descarga básicos para el tratamiento de información. 

Desde _Decide-Ganímedes_ creemos también en la globalización y es por lo que decidimos ampliar las fronteras lingüísticas. Para expandir e internacionalizar nuestra plataforma, se creó un gremio de traducción el cual ha velado porque todo esto se pusiera en marcha.


### Descripción del Sistema - x
>Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto descriptiva como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

Las principales novedades que se han llevado a cabo por el equipo de Decide-Ganímedes-Visualización son: el desarrollo de una **nueva interfaz de visualización**, el estudio de **estadísticas** sobre votaciones y la funcionalidad de **exportar resultados**.

Para ello, hemos dividido el desarrollo del proyecto en cinco sub-módulos:

* **Gráficas**: Encargado del desarrollo de gráficas para la visualización de resultados de votaciones.
* **Responsive**: Encargado del diseño general del sub-sistema de Ganímedes-Visualización.
* **Export**: Encargado de la exportación de resultados y estadísticas en distintos formatos.
* **Estadísticas**: Encargado del estudio de estadísticas sobre métricas de las votaciones.
* **Traducción**: Encargado de la internacionalización del sub-sistema de Ganímedes-Visualización en diferentes idiomas.

Para el desarrollo de la **nueva interfaz de visualización**, hemos rediseñado las vistas para votaciones no iniciadas, votaciones en curso, y votaciones finalizadas. Además, hemos añadido una nueva vista para votaciones finalizadas pero sin recuento de votos realizado. Usando el framework de [Chart.js](https://www.chartjs.org), hemos creado distintas gráficas para cada pregunta dependiendo del tipo de votación, y, dependiendo de esta, se mostrarán de una forma u otra. Haciendo uso del framework de [MaterializeCSS](https://materializecss.com), se ha rediseñado, llegando a acuerdos de parámetros de diseño con el resto de sub-sistemas, todas las vistas de visualización de votaciones, logrando así un diseño que sigue la filosofía materialize y a la vez consiguiendo una web responsive para el uso de esta en dispositivos móviles y tablets. Por otra parte, se ha añadido un selector de idiomas compartido con el resto de sub-sistemas, que da la posibilidad de mostrar las vistas en español, inglés y catalán.

En el caso del estudio de **estadísticas de votación**, hemos añadido en la vista de votaciones en curso un panel con varias estadísticas sobre las métricas del censo de la votación, en el que se incluye, entre otros, el porcentaje de votantes dependiendo de su género y del rango de edad, el tamaño del censo... etc.

Finalmente, para la **exportación de votaciones**, hemos desarrollado dos tipos de documentos a exportar. Por un lado, está la exportación de estadísticas para votaciones en curso, y por otro, exportación de resultados de votaciones finalizadas. Hemos creado cuatro tipos de exportaciones distintas: en pdf, csv, json y xml.

El listado de cambios desarrollados por el equipo son los siguientes:

1. Creación de una vista base que contiene el menú del sub-módulo.
2. Renovación del diseño de las vistas del visualizado de votaciones.
3. Exportación de resultados de votaciones en .pdf, .csv, .json y .xml.
4. Exportación de estadísticas de votaciones en .pdf, .csv, .json y .xml.
5. Estudio de estadísticas para votaciones en curso.
6. Desarrollo de gráficas para todos los tipos de votaciones finalizadas.
7. Internacionalización del sistema en español, inglés y catalán.
8. Creación de un listado de votaciones finalizadas.


### Planificación del Proyecto
>Se presentará la planificación del trabajo y qué tareas se han hecho. Haciendo hincapié en el reparto de tareas. Es importante que estén explícitas las iteraciones funcionales que se han realizado por parte de los miembro del equipo. Tenga muy en cuenta lo expresado en la sección 2.2.2 del [enunciado del proyecto](https://1984.lsi.us.es/wiki-egc/index.php/Archivo:TrabajoEGC_17_18.pdf) en cuánto a división de tareas. Recuerde que también entregará el diario del grupo por lo que no es necesario que aquí detalle lo que va en ese entregable.

La planificación del proyecto se desarrolla dentro del marco de la asignatura, que establece la existencia de 3 _milestones_ principales. Nuestro acercamiento se basa en la identificación de diferentes grupos de cambios (conocidos como iteraciones funcionales) desde la fase más temprana del proyecto. Esto fija una línea base de modificaciones común a todos los _milestones_ desde el inicio. Así, nuestro objetivo se define como la correcta implementación de esos cambios para la entrega final.

La planificación en nuestro equipo toma como base la asignación de diferentes iteraciones funcionales a los miembros. Concretamente, cada miembro será __Responsable__ de una única iteración funcional. Este hecho no limita su implementación al mismo, sino que más bien establece a la persona que debe velar por la correcta implementación y funcionamiento de cada una. A continuación se presentan las diferentes iteraciones funcionales que se han realizado, así como el miembro responsable:

- __Creación de gráficas y estudio de datos para los resultados:__ Pablo Martínez Figueroa
- __Estudios estadísticos en tiempo real sobre el censo de una votación__: Jose Antonio Carmona Fombella
- __Rediseño responsive de la interfaz de usuario:__ Jose Manuel Bellido Cuesta
- __Traducción e internacionalización de la interfaz de usuario:__ Antonio Manuel Montaño Aguilera
- __Exportación de estadísticas y resultados de las diferentes votaciones:__ Alicia Viñas Ordóñez

En la práctica es totalmente posible que cualquiera de los integrantes trabaje en una tarea de una iteración funcional de la que no es __Responsable__. Así, los miembros con una mayor implicación en el proyecto tendrán la oportunidad de realizar un mayor número de tareas y con ello balancear la carga.

 Las diferentes iteraciones funcionales pueden ser descompuestas en tareas, y estas a su vez en _incidencias_ o necesidades de cambio. El reparto de tareas ha quedado reducido entonces a la asignación de una persona para la realización de las mismas, siguiendo el proceso definido en la [Gestión de Incidencias.](https://github.com/joancafom/decide-ganimedes-visualizacion/wiki/Gesti%C3%B3n-del-Cambio#gesti%C3%B3n-de-incidencias) Esta persona toma el rol efectivo de __Encargado.__ En la práctica, la asignación de este rol por parte del __Responsable__ toma en consideración las diferentes implicaciones de los miembros. Así, previa consulta con el resto del equipo, se decide en consenso quién prefiere o necesita de la realización de una _incidencia_. 

Debemos destacar aquí que esta asignación no se realiza de forma autoritaria, pudiendo en todo momento el potencial __Encargado__ rechazar su realización por diferentes motivos. Sin embargo, la repetida realización de esta acción no es recomendable, pues puede repercutir en un desequilibro de la carga de trabajo.

En cuanto a la documentación, todos los miembros serán igualmente responsables de su corrección y tendrán el deber de realizar los apartados de la misma. Durante el proyecto, generalmente hemos redactado los procesos y la documentación asociada durante la ejecución de las reuniones de grupo, por lo que teóricamente la implicación de todos los miembros respecto a ellos debería ser la misma.

A continuación se detalla la lista de las incidencias de las que cada miembro ha tomado el rol de __Encargado__:

#### Jose Manuel Bellido Cuesta

- [Definir parámetros para desarrollar un diseño único](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/7)
- [Interfaz de Varias preguntas en la misma votación](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/10)
- [Desarrollar fichero CSS padre](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/12)
- [Desarrollar fichero CSS para not_started.html](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/14)
- [Gráfica para PostProc:Team](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/26)
- [Exportar en formato .xml](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/33)
- [Aplicar estilado a las páginas de votaciones terminadas sin recuento realizado](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/50)
- [Aplicar colores predeterminados las páginas con votaciones no finalizadas](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/51)

#### Jose Antonio Carmona Fombella

- [Estadísiticas básicas de votación](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/5)
- [Establecer plantillas para cada caso de votación](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/11)
- [Estadísiticas avanzadas de votación I](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/19)
- [Implementación de una caché para las estadísticas](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/21)
- [Estilado de las estadísticas en tiempo de votación](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/22)
- [Exportar en formato .json](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/23)
- [Acceso fallido a estadísticas en caché](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/42)
- [Adaptar las estadísticas a los cambios de los demás módulos](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/45)
- [Adaptar cálculo estadísticas a los cambios de Auth
](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/53)

#### Pablo Martínez Figueroa
- [Gráfica para PostProc:Identity](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/17)
- [Gráfica para PostProc:Seats](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/25)
- [Gráfica para PostProc:Parity](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/27)
- [Listado de votaciones terminadas](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/52)
- [Desarrollar fichero CSS para list_ended.html](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/54)

#### Antonio Manuel Montaño Aguilera
- [Desarrollar fichero CSS para ended.html](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/13)
- [Traducir los archivos ended.html](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/38)
- [Traducir los archivos ongoing.html](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/39)
- [Página para una votación terminada sin su recuento realizado](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/49)
- [Traducir la interfaz a otros idiomas](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/8)

#### Alicia Viñas Ordóñez
- [Exportar en formato .pdf](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/2)
- [Aplicar estilo CSS a las plantillas de los resultados que se exportan](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/16)
- [Exportar en formato .csv](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/18)
- [Estadísticas avanzadas de votación II](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/20)
- [Gráfica para PostProc:Weight](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/24)
- [Exportar en formato .png](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/32)
- [Porcentaje de participación por sexos](https://github.com/joancafom/decide-ganimedes-visualizacion/issues/34)

La imputación de horas de cada una de ellas puede consultarse en el [Diario de Equipo.](https://github.com/joancafom/decide-ganimedes-visualizacion/wiki/Diario-de-Equipo)

### Entorno de Desarrollo

En _Decide-Ganímedes-Visualización_ hemos creado una máquina virtual basada en Ubuntu 18.04.1 LTS. Todo el equipo ha trabajado sobre una copia de dicha máquina. En ella se han instalado las herramientas necesarias para desarrollar nuestro proyecto:

* Intérprete de _Python 3_, incluido de serie en nuestra distribución.

* _Visual Studio Code v1.28.2_ o posterior
    * Descargar desde [este](https://code.visualstudio.com/) enlace e instalarlo.
    * [Opcional] Una vez instalado _VSCode_, descargar e instalar desde la propia _IDE_ las extensiones _Python_ y _Django_.

* _Venv_ de _Python_, que proporciona la posibilidad de crear entornos virtuales
	* ``` $ apt-get install python3-venv ```

* Mediante Git clonamos el repositorio en la carpeta /Documentos y ejecutamos los siguientes comandos:

    1. Vamos al directorio donde se encuentre el repositorio (_/Documentos/decide-ganimedes-visualizacion_) y ejecutamos los siguientes comandos para crear un entorno virtual e instalar los componentes necesarios para el desarrollo.
	    * ```$ python3 -m venv env```   
	    * ```$ env/bin/pip3 install -r requirements.txt```
	    
    2. De nuevo ejecutamos otro comando, esta vez ```$ env/bin/pip3 install -U pylint```, un analizador de código bastante completo para _VSCode_. 
    
    3. Debido a la configuración del fichero _.gitignore_ y para evitar conflictos entre los distintos módulos se ha excluido del repositorio el fichero necesario _local_settings.py_. Lo descargamos y descomprimimos del siguiente [enlace](https://www.dropbox.com/s/mhidqdoomj82c2a/GanimedesVisualizacionConfiguracion.zip?dl=0). A continuación, lo copiamos a la ruta _decide-ganimedes-visualizacion/decide_.
   
    4. Abrimos _VSCode_ continuación, y seleccionamos la carpeta de nuestro proyecto _"decide-ganimedes-visualizacion"_. Ejecutamos ahora los siguientes comandos desde la consola integrada del editor para inicializar el proyecto:
   	    * ```$ source env/bin/activate```   (establece el entorno virtual de Python)
   	    *  ```$ cd decide```
	    * ```$ python3 manage.py makemigrations```
	    * ``` $ python3 manage.py migrate ```
	    * ``` $ python3 manage.py compilemessages ```
	    
    5. Ahora procedemos a crear un usuario con permisos de administrador. Para ello, ejecutamos en la misma localización que el paso anterior el siguiente comando: ```$ python3 manage.py createsuperuser```. Se nos solicitarán ciertos datos que deberemos proporcionar para crear este usuario.
    
    6. Por último, ejecutamos el comando ```$python3 manage.py runserver ``` para inicializar el servidor en local y poder visualizar cambios.

Nota: Este proceso de configuración y puesta a punto en la práctica ha sido simplificado mediante el uso de unos _Scripts_ de producción propia y __especialemente diseñados para nuestra máquina.__ Se pueden consultar estos _Scripts_ que se encuentran en el mismo _.zip_ que el archivo _local_settings.py_ en el siguiente [enlace](https://www.dropbox.com/s/mhidqdoomj82c2a/GanimedesVisualizacionConfiguracion.zip?dl=0).