## Contexto general del sistema

![](https://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xfa1/v/t34.0-12/11356290_10205675760687384_568505244_n.jpg?oh=cea8c2a9c831a7372015946aa99432c4&oe=557076F2&__gda__=1433462266_00dc33cf8f1daad302870c40f327387c)

En este diagrama, se puede entender el contexto del sistema. En el diagrama se pueden ver los diferentes actores que tienen el sistema y algunas de las interacciones que hay entre ellos:
* **Nuevo usuario:** Este es el usuario que usa por primera vez nuestro sistema, ya sea en la aplicación en móvil o en la página web.
* **Usuario suscriptor:** Estos usuarios, ya registrados al sistema, son aquellos que buscan y se suscriben a otros usuarios. Estos usuarios reciben las recetas publicadas y algunas interacciones hechas por los usuarios a los que están suscritos.
* **Usuario publicador:** Los usuarios publicadores son los usuarios que publican sus recetas en nuestro sistema. 
* **Redes sociales:** Son redes sociales como Facebook, Google+ y Twitter que son usadas como una opción que tienen los usuarios para registrarse a nuestro sistema.
* **Supermercados:** Es el conjunto de supermercados que ofrecen sus productos por medio de nuestro sistema, ofreciendo productos puntuales para algunas recetas.
* **Sistema:** El sistema es el conjunto de operaciones que hacemos en nuestros servidores para poder ofrecer un servicio satisfactorio para los usuarios y para los supermercados

## Patrones de arquitectura

### Arquitectura por capas

![imagen tomada de http://www.guidanceshare.com/](http://www.guidanceshare.com/images/9/96/Layers.PNG)

Para lograr separar la lógica de negocio con los datos recogidos y la presentación de nuestro sistema, y además para lograr un bajo acoplamiento y una alta cohesión, escogimos la arquitectura por capas. La arquitectura por capas nos permite desarrollar la aplicación en niveles diferente (datos, lógica de negocio y presentación), lo que nos facilita la capacidad de pruebas y la mantenibilidad del sistema, ya que si hay cambios puntuales o se requieren pruebas, solo hay que cambiar el nivel especifico que afecta el cambio.

## Patrones de diseño

En nuestro sistema vamos a usar algunos patrones de diseño, los cuales nos facilitan algunos aspectos del desarrollo del sistema. Un ejemplo de estos patrones que vamos a utilizar es el patrón facade o fachada que, en nuestro caso, provee una interfaz simple para que nuestra capa de presentación se conecte fácilmente con todos los componentes de la capa de negocios y, así, facilitar la interacción de la capa de negocios con la capa de presentación.
