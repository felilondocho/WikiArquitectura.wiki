## Vista lógica

![](http://i.imgur.com/tT0MCtn.png)

### Catalogo de elementos

* **User:** Es la persona que interactúa con el sistema.
* **User's smartphone:** Es el dispositivo que usa al usuario (Android o iOS) para ingresar a nuestra aplicación. En la aplicación esta la **GUI** (graphic user interface) que es la interfaz gráfica con la que interactúa el usuario para usar nuestro sistema.
* **User's PC:** Es el dispositivo por el cual el usuario ingresa a nuestro sistema por medio de la página web, por medio de un browser que carga la interfaz gráfica de la página para que el usuario interactúe con nuestro sistema.
* **Facade:** Es un patrón de diseño que provee de una interfaz unificada simple para acceder a los componentes que hay en la capa de negocios.
* **Modulo de gestión de recetas:** Este módulo es el encargado de todas las acciones que se pueden hacer con las recetas. Acciones como publicar receta, modificar recetas, eliminar receta, compartir receta, comentar receta, puntuar receta y otras acciones son posibles gracias a este módulo.
* **Modulo de gestión de usuarios:** Este módulo es el responsable de que los usuarios puedan modificar su perfil, cambiando su información personal, sus imágenes y otras características que tiene disponibles el usuario en el perfil.
* **Modulo de autenticación:** Es el modulo responsable del registro y del acceso de los usuarios a nuestro sistema. Estos métodos pueden ser mediante un tercer, utilizando redes sociales como Facebook, Google+ y Twitter; o por medio de nuestro sistema.
* **Modulo de ventas y publicidad:** Es el encargado de conectarse con los supermercados y permitirles hacer publicidad de sus productos en algunas de las recetas publicadas por los usuarios o ser sponsor de algunos usuarios seleccionados por algunos supermercados. También se encarga de recolectar los datos de las recetas y de las publicidades en ellas para hacer análisis de ellas para enviar los resultados a los supermercados y tomar decisiones a futuro.
* **Supermercados:** Son los supermercados a los cuales el sistema se conecta para enviarle la información recolectada y analizada para que ellos ofrezcan sus productos en nuestro sistema.
* **Redes sociales:** Son algunas redes sociales, las cuales pueden ser usadas por nuestros usuarios para registrarse, acceder al sistema y compartir sus recetas en las redes sociales.
* **DAOs:** los DAOs (Data access objects) son otro patrón de diseño que utilizamos para darle una abstraccion a la capa de datos y poder conectarla con la capa de negocio fácilmente. En nuestro sistema tenemos 3 DAOs: El **recetasDAO**, el **VyPDAO** (ventas y publicidad) y el **usuariosDAO** que se conectan a las bases de datos de recetas, ventas y publicidad y usuarios respectivamente.
* **Bases de datos:** En nuestro sistema hay 3 bases de datos: la de usuarios, que guarda toda la información personal y de los perfiles de los usuarios; la de ventas y publicidad, que guarda toda la información que recolecta y analiza el módulo de ventas y publicidad; y la base de datos de recetas, que guarda todas las recetas subida por los usuarios.

###Justificación
En esta vista se puede ver los componentes a grandes rasgos del sistema y con que otros componentes se conectan. En esta vista se puede observar que hay 3 capas definidas, la de presentación que está en la interfaz gráfica del usuario (no importa si es usuario móvil o usuario web), la de negocios donde se hacen todas las operaciones clave para el funcionamiento del sistema (módulos de usuarios, de recetas, de autenticación y de ventas y publicidad) y tiene una fachada que se conecta a la capa de presentación y la capa de datos, donde tiene las bases de datos donde se guarda la información de los usuarios, de las recetas y de la información necesaria para la venta y publicidad con sus respectivos data access objects.

## Vista de interacción

![](http://i.imgur.com/3JGgDI5.png)

En esta vista podemos ver como interactúan varios componentes del sistema cuando se hace una operación simple como ingresar al sistema y publicar una receta. Empieza sobre la interacción que hace el usuario en su dispositivo (ya sea móvil o web). 

Esta interacción hecha por el usuario que busca ingresar al sistema, hace que el interfaz gráfica (GUI) mande una señal a la fachada de la capa de negocios diciendo que el usuario se quiere autentificar, esta fachada activa los métodos que usan los componentes necesarios para la acción que se quiere realizar, en este caso activa el método autenticación en el módulo de autenticación; el cual toma, en este caso, los datos suministrados por el usuario y los compara con los datos que hay en la base de datos de usuarios. Si los datos son incorrectos se le notifica al usuario. Si los datos suministrados por el usuario concuerdan con los datos que hay en la base de datos, el usuario puede publicar la receta.

## Vista física

![](http://i.imgur.com/4OpY5d2.png)

En la vista física se puede observar como interactúan físicamente los componentes de nuestro sistema. Los usuarios se dividen en 3 tipos, el usuario web, que usa un browser y entra a una página HTTP5; el usuario móvil con dispositivo Android, que usa la aplicación .apk para conectarse con nuestro servicio y el usuario móvil con dispositivo iOS, que usa el .ipa para conectarse con nuestro sistema.

En el back-end, tenemos varios servidores replicados para la lógica de negocio y su fachada. El usuario se conecta a estos servidores por medio de REST, si es usuario móvil, o por medio de un request de HTTP, si es usuario web.  También hay varios servidores dedicados a la capa de datos, los cuales corren mySQL y tienen las tablas y los data access objects, que son llamados por la capa de negocios para ejecutar operaciones de la lógica de negocios.
