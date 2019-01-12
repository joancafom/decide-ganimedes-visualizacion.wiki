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

Para poder hacer un seguimiento del _Estado_ de la incidencia, también se añadirá al proyecto _Estado_:

![Estado](https://i.ibb.co/Rvrg42x/Estado.jpg)

Por último, se añade al _Milestone_ correspondiente:

![Milestone](https://i.ibb.co/5cV0mKX/Milestone.jpg)

**Paso 2: Aceptación y comienzo de la incidencia**

Al añadir esta incidencia, automáticamente su _Estado_ pasa a ser _Nuevo_. El responsable de la incidencia deberá, si procede, aceptar la incidencia pasando su _Estado_ a _Aceptado_. El protocolo de la evolución del estado viene definido en la [Gestión de incidencias](https://github.com/joancafom/decide-ganimedes-visualizacion/wiki/Gesti%C3%B3n-del-Cambio#estado). Tras esto, el responsable designará un encargado para que resuelva la incidencia. En este caso, el encargado será Antonio Montaño (_Reloxed_ en GitHub):

![Aceptado y encargado](https://i.ibb.co/XVpc6j6/Aceptado-y-encargado.jpg)
![Estado](https://i.ibb.co/37WhzxR/Proyecto.jpg)

Cuando el encargado de la incidencia comience a resolverla, éste deberá pasar el estado de dicha incidencia a _Comenzado_. En este momento se procede a resolver la incidencia.

**Paso 3: Resolución de la incidencia**

Para proceder a resolver la incidencia, el encargado deberá operar en la rama asignada a la funcionalidad correspondiente, en este caso _traduccion_. Lo primero será traer los cambios que haya en la rama _develop_ para trabajar con el código lo más actualizado posible. Se hará con el siguiente comando:

```
$ git pull origin develop
```

Cuando tenemos el proyecto actualizado, el encargado comenzará a cambiar el código necesario para resolver la incidencia. Para ello usará el entorno de desarrollo en nuestra máquina virtual Visual Studio Code. Se harán los cambios necesarios para traducir al completo el archivo _ended.html_:

![Cambios en el código](https://i.ibb.co/C62KgVb/Trans.jpg)

En este caso, se identifican todas las cadenas de caracteres y se le añade la propiedad _trans_. Por ejemplo, para traducir la cadena _Team_, se hará de la siguiente forma:

```
{% trans "Team" %}
```

Tras esto, se añadirán a los archivos de localización tanto de español como de catalán de la siguiente forma. Este archivo se llama _django.po_:

1. Se indica el archivo y la línea donde se encuentra dicha palabra o frase.
2. Se indica la _id_ del mensaje, es decir, lo que se encuentra entre las comillas en _trans_.
3. Se añade la traducción del mensaje.

```
#: visualizer/templates/visualizer/ended.html:36
msgid: "Team"
msgstr: "Equipo"
```

![Traducciones añadidas al archivo](https://i.ibb.co/YfynqrD/Django-po.jpg)

Una vez añadidas, se ejecutará el siguiente comando:

```
django-admin compilemessages
```

Esto añadirá los mensajes a un archivo compilado llamado _django.mo_ que será leído por la aplicación para realizar la traducción correctamente. Como se puede comprobar, se ha realizado la traducción correctamente:

![Traducciones correctas](https://i.ibb.co/QbmzdTK/Traduccion-Realizada.jpg)

Una vez comprobado, el encargado subirá a su rama los cambios, siguiendo la plantilla definida en [Guía de los commits](https://github.com/joancafom/decide-ganimedes-visualizacion/wiki/Gesti%C3%B3n-del-C%C3%B3digo-Fuente#gu%C3%ADa-de-los-commits) con el siguiente comando:

```
$ git add . (Añade a _stage_ todos los cambios)
$ git commit -a (Esto permite editar la información del _commit_)
$ git push
```

Además, en el _commit_ deberá referenciar la incidencia a la que está vinculado el _commit_. Por ejemplo:

![Commit](https://i.ibb.co/9s4vZYS/Commit.jpg)

**Paso 4: Cierre de la incidencia**

Una vez resuelta la incidencia, el encargado la pasa a _Estado Arreglado_ en el proyecto. Tras esto, como en este caso el responsable de la incidencia es el encargado de la misma, deberá asignar a alguien para que verifique que se ha cumplido el objetivo marcado al abrirse. Jose Antonio Carmona (_joancafom_ en GitHub) será el verificador en este caso:

![Verificador](https://i.ibb.co/RNTFPJf/Verificador.jpg)

El verificador, una vez que comprueba que el objetivo se ha cumplido, pasará el _Estado_ a _Verificado_, faltando solo que el responsable de la incidencia la pase a _Cerrado_ y cierre la incidencia.