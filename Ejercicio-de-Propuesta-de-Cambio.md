>Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

El ejercicio propuesto para describir el proceso a seguir a la hora de resolver una incidencia fue realizado con anterioridad, concretamente para el Milestone 2. Se ignorará la traducción del archivo ended-export.html

**Ejercicio propuesto**

Se va a proceder a la internacionalización del archivo _template ended.html_, tanto al español como al catalán, de forma que cuando se cambie de idioma en la aplicación se muestren los dos lenguajes correctamente.

**Paso 1: Abrir la incidencia correspondiente**

Para empezar, debemos abrir una incidencia que describa lo que se quiere alcanzar con ésta de forma clara.

![Descripción de la incidencia](https://i.ibb.co/JRVRKXG/Issue-abierta.jpg)

Una vez añadida la descripción y la rama a la que pertenece dicha incidencia, se deberá asignar al responsable de dicha iteración funcional. En este caso, será Antonio Montaño (_Reloxed_ en GitHub):

![Assignee](https://i.ibb.co/10P2c8v/Assignee.jpg)

Tras esto, se le añadirá los _labels_ correspondientes a la incidencia. Para ésta, al tratarse de una mejora del proyecto, se le etiquetará como _mejora_, además de añadirle una prioridad media:

![Labels](https://i.ibb.co/Rvrg42x/Estado.jpg)

Para poder hacer un seguimiento del _Estado_ de la incidencia, también se añadirá al proyecto _Estado_:

![Estado](https://i.ibb.co/gj1M0Kb/Labels.jpg)

Por último, se añade al _Milestone_ correspondiente (El _Milestone_ al que se añadió fue el M2, no el M3):

![Milestone](https://i.ibb.co/5cV0mKX/Milestone.jpg)

**Paso 2: Aceptación y comienzo de la incidencia**

Al añadir esta incidencia, automáticamente su _Estado_ pasa a ser _Nuevo_. El responsable de la incidencia deberá, si procede, aceptar la incidencia pasando su _Estado_ a _Aceptado_. Tras esto, el responsable designará un encargado para que resuelva la incidencia. En este caso, el encargado será Antonio Montaño (_Reloxed_ en GitHub):

![Aceptado y encargado](https://i.ibb.co/XVpc6j6/Aceptado-y-encargado.jpg)

Cuando el encargado de la incidencia comience a resolverla, éste deberá pasar el estado de dicha incidencia a _Comenzado_. En este momento se procede a resolver la incidencia.

**Paso 3: Resolución de la incidencia**

Para proceder a resolver la incidencia, el encargado deberá operar en la rama asignada a la funcionalidad correspondiente, en este caso _traduccion_. Lo primero será traer los cambios que haya en la rama _develop_ para trabajar con el código lo más actualizado posible. Se hará con el siguiente comando:

`$ git pull origin develop`

Cuando tenemos el proyecto actualizado, el encargado comenzará a cambiar el código necesario para resolver la incidencia. Para ello usará el entorno de desarrollo en nuestra máquina virtual Visual Studio Code. Se harán los cambios necesarios para traducir al completo el archivo _ended.html_:

![Cambios en el código](https://i.ibb.co/C62KgVb/Trans.jpg)

En este caso, se identifican todas las cadenas de caracteres y se le añade la propiedad _trans_. Por ejemplo, para traducir la cadena _Team_, se hará de la siguiente forma:

`{% trans "Team" %}`

Tras esto, se añadirán a los archivos de localización tanto de español como de catalán de la siguiente forma:

1º: Se indica el archivo y la línea donde se encuentra dicha palabra o frase.
2º: Se indica la _id_ del mensaje, es decir, lo que se encuentra entre las comillas en _trans_.
3º: Se añade la traducción del mensaje.

'#: visualizer/templates/visualizer/ended.html:36
msgid: "Team"
msgstr: "Equipo"`