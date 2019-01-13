El ejercicio propuesto para describir el proceso a seguir a la hora de resolver una incidencia fue realizado con anterioridad, concretamente para el _milestone_ 2. Con objeto de simplificar las demostraciones se ignorará por la traducción del archivo _ended-export.html_, tarea que en la actualidad se encuentra completada.

## Ejercicio propuesto

El template _ended.html_ se encuentra únicamente en inglés. Se requiere proceder a la internacionalización del mismo, tanto al español como al catalán, de forma que cuando se cambie de idioma en la aplicación se muestren los dos lenguajes correctamente.

**Paso 1: Abrir la incidencia correspondiente**

Para empezar, debemos abrir una incidencia que refleje la necesidad de un cambio en el sistema. Esta debe ser clara y seguir el formato establecido en [Plantilla de Incidencias internas](https://github.com/joancafom/decide-ganimedes-visualizacion/wiki/Gesti%C3%B3n-del-Cambio#plantilla-de-incidencias-internas).

![Descripción de la incidencia](https://i.ibb.co/qj5fcPw/Issue-abierta.jpg)

Una vez añadida la __descripción__ y la __rama__ a la que pertenece dicha incidencia, se deberá asignar al responsable de la iteración funcional a la que haga referencia. En este caso, la _issue_ alude a las traducciones, cuyo responsable es Antonio Montaño (__@Reloxed__):

![Assignee](https://i.ibb.co/10P2c8v/Assignee.jpg)

Tras esto, se le añadirán las etiquetas de prioridad y tipo correspondientes, según establece la [Gestión de incidencias](https://github.com/joancafom/decide-ganimedes-visualizacion/wiki/Gesti%C3%B3n-del-Cambio#etiquetas-prioridades-y-tipos). En este caso, se le etiquetará como una _mejora_ con _prioridad:media_:

![Labels](https://i.ibb.co/gj1M0Kb/Labels.jpg)

Para poder hacer un seguimiento del _Estado_ de la incidencia, también se añadirá al proyecto _Estado_. De esta forma, la incidencia quedará añadida al panel Kanban con el resto de tareas del proyecto:

![Estado](https://i.ibb.co/Rvrg42x/Estado.jpg)

Por último, se añade al _Milestone_ correspondiente:

![Milestone](https://i.ibb.co/5cV0mKX/Milestone.jpg)

**Paso 2: Aceptación y comienzo de la incidencia**

Al añadir esta incidencia, automáticamente su _Estado_ pasa a ser _Nuevo_. El __Responsable__ de la incidencia deberá, si procede, aceptarla pasando su _Estado_ a _Aceptado_. Este protocolo de la evolución del estado viene definido de forma más extensa en la [Gestión de incidencias](https://github.com/joancafom/decide-ganimedes-visualizacion/wiki/Gesti%C3%B3n-del-Cambio#estado). Tras esto, el __Responsable__ designará un __Encargado__ para que resuelva la incidencia y dejará constancia de ello mediante la publicación de un comentario. En este caso, el encargado será Antonio Montaño (__@Reloxed__):

![Aceptado y encargado](https://i.ibb.co/XVpc6j6/Aceptado-y-encargado.jpg)
![Estado](https://i.ibb.co/37WhzxR/Proyecto.jpg)

Cuando el __Encargado__ de la incidencia esté listo para comenzar a trabajar en ella, este deberá pasar el _Estado_ de la misma a _Comenzado_. Es entonces el momento de empezar su resolución.

**Paso 3: Resolución de la incidencia**

Para proceder a resolver la incidencia, el __Encargado__ deberá operar en la rama asignada a la funcionalidad correspondiente, siendo en este caso la de _traduccion_. 

Primero, traeremos los cambios que haya en la rama de desarrollo principal (_develop_) para garantizar que disponemos de una copia del código más actualizado posible. Se hará con el siguiente comando:

```
$ git pull origin develop
```

Ahora, el encargado está preparado para comenzar a cambiar el código necesario para resolver la incidencia. Para ello usará _Visual Studio Code_, el entorno de desarrollo configurado por defecto en nuestra máquina virtual. En este caso específico, se harán los cambios necesarios para traducir al completo el archivo _ended.html_:

![Cambios en el código](https://i.ibb.co/C62KgVb/Trans.jpg)

En este caso, se identifican todas las cadenas de caracteres a traducir, se las rodea y y se les añade la sentencia _trans_. Por ejemplo, la cadena _"Team"_ quedará de la siguiente forma:
```
{% trans "Team" %}
```

Django usa unos archivos de localización que establecen una relación entre la id de un mensaje y su traducción. Este archivo se conoce como _django.po_. Tras realizar el paso anterior, se añadirán al mismos las correspondientes traducciones en español y catalán de la siguiente forma:

1. Se indica el archivo y la línea donde se encuentra dicha palabra o frase.
2. Se indica la _id_ del mensaje, que se corresponde con el texto entrecomillado en la sentencia _trans_.
3. Se añade la traducción del mensaje.

```
#: visualizer/templates/visualizer/ended.html:36
msgid: "Team"
msgstr: "Equipo"
```

![Traducciones añadidas al archivo](https://i.ibb.co/YfynqrD/Django-po.jpg)

Una vez añadidas, se ejecutará el siguiente comando:

```
$ django-admin compilemessages
```

Esto añadirá los mensajes a un archivo compilado llamado _django.mo_ que será leído por la aplicación para realizar la traducción correctamente:

![Traducciones correctas](https://i.ibb.co/QbmzdTK/Traduccion-Realizada.jpg)

El __Encargado__ ahora subirá a su rama los cambios mediante le realización de un commit. Para ello, se seguirá la plantilla definida en [Guía de los commits](https://github.com/joancafom/decide-ganimedes-visualizacion/wiki/Gesti%C3%B3n-del-C%C3%B3digo-Fuente#gu%C3%ADa-de-los-commits) así como las directrices allí marcadas. Se ejecutarán entonces los siguientes comandos:

```
$ git add . (Añade a stage todos los cambios)
$ git commit
$ git push
```

Además, en el _commit_ deberá referenciar la incidencia a la que está vinculado el _commit_. Por ejemplo:

![Commit](https://i.ibb.co/9s4vZYS/Commit.jpg)

**Paso 4: Cierre y verificación de la incidencia**

Una vez resuelta la incidencia, el __Encargado__ la pasa a _Arreglado_ en el tablero de proyecto. Tras esto llega el turno de la verificación. Como el responsable de la _issue_ coincide con el miembro __Encargado__, deberá designarse una segunda persona que tome el papel de __Revisor__. Para este ejemplo, esta persona será Jose Antonio Carmona (__@joancafom__).

![Verificador](https://i.ibb.co/RNTFPJf/Verificador.jpg)

Para realizar la verificación, el miembro en cuestión se descarga los últimos cambios que existen en la rama a la que la funcionalidad hace referencia. Una vez que comprueba que el objetivo se ha cumplido, pasará el _Estado_ a _Verificado_.

Resta el responsable de la iteración funcional por mover la incidencia a _Cerrado_ y proceder con su cierre efectivo.