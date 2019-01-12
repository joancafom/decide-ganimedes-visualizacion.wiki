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

Desde _Decide-Ganímedes-Visualización_ nos hemos enfrentado a la mejora de la visualización de resultados de votaciones de la plataforma _Decide_. Para ello, hemos añadido nuevas funcionalidades y mejorado algunas de las existentes. Estas funcionalidades potencian las posibilidades de éxito de esta plataforma ya que se centran en atraer a más personas al uso de la plataforma. Hemos desarrollado una representación gráfica de los resultados y mejorado su estética, hemos añadido un estudio estadístico de resultados (incluso para votaciones en curso) y la posibilidad de su descarga en distintos formatos para su estudio. Además, se ha añadido soporte para múltiples idiomas, permitiendo la internacionalización de la plataforma. Todo esto no hubiese sido posible sin la coordinación con los demás subsistemas de _Decide-Ganímedes_. 

### Introducción y contexto - x
>Se pondrá en contexto el proyecto elegido y los aspectos fundamentales para entender el resto del documento. La introducción es como un resumen ampliado.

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

En el caso de el estudio de **estadísticas de votación**, hemos añadido en la vista de votaciones en curso [no acabado jeje]



### Planificación del Proyecto
>Se presentará la planificación del trabajo y qué tareas se han hecho. Haciendo hincapié en el reparto de tareas. Es importante que estén explícitas las iteraciones funcionales que se han realizado por parte de los miembro del equipo. Tenga muy en cuenta lo expresado en la sección 2.2.2 del [enunciado del proyecto](https://1984.lsi.us.es/wiki-egc/index.php/Archivo:TrabajoEGC_17_18.pdf) en cuánto a división de tareas. Recuerde que también entregará el diario del grupo por lo que no es necesario que aquí detalle lo que va en ese entregable.



### Entorno de Desarrollo
>Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo.