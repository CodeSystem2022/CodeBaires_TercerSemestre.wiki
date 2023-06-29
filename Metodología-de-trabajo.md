<h1 align="center">  Nuestro equipo está trabajando con un mix entre el método Scrum y Kanban. Tomamos lo que nos sirve de cada método y lo adaptamos a nuestra metodología de trabajo para que las entregas sean eficientes </h1>

### Comenzamos explicando nuestra forma de trabajo:

* No tenemos Dailys pero si una charla durante el día en el grupo de Whatsapp para saber en qué estado está el issue asignado, si hay algún bloqueante y qué actividades tomará cada uno durante el día.

* Solemos tener una Weekly (una reunión semanal) en la que nos ponemos de acuerdo en cómo vamos a organizarnos durante la semana y quién va a ser el Scrum Master designado para el siguiente Sprint. Nuestra idea fue que el Sprint (Milestone) dure una semana para que cada integrante del grupo pueda participar del rol de Scrum Master.

* Nos manejamos con un tablero de trabajo que tendrá distintas columnas por estado (https://github.com/orgs/CodeSystem2022/projects/17):

:books: BACKLOG: Todas las tareas pendientes de refinamiento (aquellas tareas que aún no están asignadas para el Sprint)

:exclamation: TO DO: Todas las tareas que se realizarán en el Sprint activo

:fast_forward: IN PROGRESS: Aquellas tareas que se están realizando por cada uno de los integrantes del grupo en el correspondiente Sprint

:stop_sign: BLOCKED: Aquellas tareas que están bloqueadas

:thumbsup: DONE: Las tareas finalizadas

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/e6b1dbd1-6543-4fbc-8199-3b330f101fd9)

### Comienzo del Sprint:

A cada Sprint se le asigna un Milestone:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/160c135f-e299-4c78-8f37-263bb7d0272c)

En este caso podemos ver que el nuevo Milestone se llama Sprint_6. Dentro de la descripción del mismo se encuentra la fecha que abarca, el nombre de Scrum Master asignado, la cantidad de issues y el progreso.
También podemos ver que a la fecha de estar redactando este trabajo tenemos 5 Milestones cerrados que corresponden a anteriores Sprints.

Nos vamos a la opción “Projects” de nuestro repositorio y seleccionamos el proyecto correspondiente:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/291c7ee7-395a-4e24-b065-d97aca7b39f6)

Creamos los issues correspondientes al Sprint (se incluyen todos los ejercicios de Programación III y Laboratorio III dados en la semana). Es por eso que nuestro Sprint comienza los jueves y cierra los miércoles. Para poder tener todos los ejercicios que se dieron esa semana dentro del Sprint:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/b78e535b-edd4-4e64-a2cd-b23e59569295)

* Asignamos un título al issue (se compone del nombre del lenguaje, el número de lección y el nombre de la parte de la lección a realizar)
* Le agregamos las labels (etiquetas), en este caso con el nombre del lenguaje y la materia a la que corresponde. En nuestro ejemplo sería “Python” y “Laboratorio III”. Esto hace que sea más fácil identificarlo
* Le asignamos el Milestone correspondiente. En nuestro ejemplo el “Sprint_6”.
* Le asignamos el repositorio en el que vamos a subir nuestro código
* Y le definimos el status. En el ejemplo es “Backlog”. Porque aún no comenzó el Sprint.
* También en asignee le asignamos a la persona encargada de resolverlo.
* El issue nos muestra el nombre del integrante del equipo que lo generó (En nuestro caso quien genera y asigna los issues es el Scrum Master designado).


Así se ve nuestro tablero cuando cargamos todos los issues y le asignamos el status “Backlog” antes de iniciar el Sprint:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/97671bf8-92df-4a43-b749-75b221864d98)


Cuando comienza el Sprint el Scrum Master pasa los issues al status “To Do”:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/eb42b023-9fe1-4bfc-9348-4f91c8f288dd)


Así se ve nuestro tablero luego de pasar los issues al status “To Do”:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/d36e5430-1421-4bfb-b34d-859b09d2d3a1)

Si nos vamos a la opción issues de nuestro repositorio veremos lo siguiente:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/f16f2b8f-b4c6-4d20-a4b4-6322031ab2ad)


Todos los issues cargados junto con sus labels, el milestone que se le asignó y la persona asignada a ese issue. También desde este lugar podremos crear nuevos issues. No solo desde nuestro tablero.
Esta sección nos permite ver las etiquetas y los Milestones y desde ahí también podemos agregar o modificar:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/19c05a9f-c2dc-43b9-8999-e9ae9e2e80fd)

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/95d7f587-9077-4469-927a-144f09a7b527)


Como equipo decidimos trabajar con una rama para cada issue. Es decir que cada developer asignado a un issue debe crear una rama partiendo de main para cargar el código correspondiente a su issue.

Cuando el developer asignado comienza a trabajar en su issue debe pasarlo al status “In Progress”:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/a2161753-9316-42cc-a7e3-6c57822d5c5c)


Una vez que termina de realizar la subida de su código a la rama correspondiente debe realizar un “Pull Request” (nosotros lo llamamos PR) para que su código sea revisado y aprobado por el Scrum Master o por alguien del equipo. Así aparece el PR en nuestro repositorio:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/a4e584da-3eee-4b24-a778-7747987efbf6)


Este PR se va a agregar al issue para que esté linkeado y tenga trazabilidad. Esto se puede hacer a través de la opción Development:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/ab3d7b26-566a-4550-b793-ac38a38eeeef)


Allí seleccionamos el PR generado que corresponde al issue y tocamos el botón “Apply” para que se linkee:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/6069e775-99fb-4f53-9005-196cf75391af)

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/dc08a724-5ca3-49aa-a63d-8bc397e2391c)


Cuando este PR se linkea nos dice que al mergear esta rama exitosamente a main nuestro issue pasará a cerrarse y automáticamente GitHub lo pasará al status “Done”.

Verificamos que el PR no tenga ningún inconveniente y lo mergeamos a main:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/f6bd48b4-ff25-4751-980e-8aba12bfe293)


Nos muestra que la rama no tiene conflictos con main. Solo nos resta clickear en “Merge pull request”:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/2bbf5a9e-a128-4d59-872e-561bf5089510)


Luego de realizar el merge podemos ver que efectivamente el o los issues linkeados a ese PR se cerraron. 

Luego de realizar el merge del PR borramos la rama correspondiente para no generar confusiones.

Como citamos anteriormente nuestos issues pasan automáticamente al status “Done”:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/645da261-3d6b-46a1-aa79-066c68c6308b)


Una vez que el issue se cierra podemos ver que nuestro Milestone se actualiza. Ahora tenemos “2 closed” (2 issues cerrados), 13 open (13 issues abiertos) y el porcentaje de completitud aumentó. Ahora es el 13%:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/02113040-c94c-4f5f-833f-9a94e3692815)


Por otro lado, también podemos notar que al realizar la aprobación del PR con el merge correspondiente nuestra rama main se actualizó:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/3aef812a-166e-480d-a229-03ab91df36a1)


Vemos el nro de PR #176 que veíamos anteriormente pero ahora mostrando que se mergeó.

Cuando se terminan de completar todos los issues con el procedimiento anterior podemos notar que nuestro Milestone está completo. Es decir que podemos cerrarlo. En nuestro equipo somos muy responsables con esto. El Milestone debe estar completo en el tiempo asignado correspondiente. Si alguno de los asignados a los issues no pudiera cumplir su tarea, el issue se reasigna para poder completarse.
En la imagen que sigue podemos ver la fecha y hora de cierre del Milestone:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/8af25760-7a3e-44b4-8e66-5acfcb12d837)

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/acd3af72-5582-40d4-be52-50c5636d9cd4)

Luego de cerrar el Milestone procedemos a generar un nuevo release que corresponderá al Sprint finalizado.
Vamos a la opción “Releases” en la portada de nuestro repositorio. Nos redirige a una página con todos los releases que tenemos generados. Hacemos click en “Draft a new release”:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/4609fb4d-b8b8-422c-a949-0af0d80f516d)


Luego generamos una etiqueta para el nuevo release. En este caso será “CodeBaires_Sprint_6”:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/e9d53a8d-a939-4084-a996-76cafabdf00b)


Una vez creada la etiqueta se la asignamos, le agregamos un título, seleccionamos la opción “Set at the latest release” (para que aparezca en la portada del repositorio como el release más reciente) y hacemos click en “Publish Release”:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/29ab7874-863c-48d7-9c76-168b20449bac)


Luego de esto podemos ver cómo nuestro release fue creado:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/5306d9a9-ac2f-409b-a0b6-b9532c6323b1)


Y en la portada de nuestro repositorio aparece como el último release:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/c45b9a0b-3a5f-4d1e-ad96-83c5fedc52b5)


Como paso final antes de comenzar un nuevo Sprint lo que hacemos es actualizar nuestro readme agregando el nuevo release al sprint correspondiente:

![image](https://github.com/CodeSystem2022/CodeBaires_TercerSemestre/assets/77170481/4dd33eb2-059c-45b6-9830-1fe63f722d02)


 






