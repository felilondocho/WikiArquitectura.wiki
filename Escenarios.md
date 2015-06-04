
### Escenario #0001 
***

**Descripción:** Yo, como usuario final de la aplicación, deseo poder ver la receta que quiero y, en circunstancias normales, el sistema debe mostrarme la receta en menos de 3 segundos.

**Afecta:** Disponibilidad, usabilidad, escalabilidad y portabilidad

**Origen del Estimulo:** Usuario final

**Estimulo:** Ver la imagen que el usuario desea

**Entorno:** Circunstancias normales

**Artefacto:** Base de datos con recetas

**Respuesta:** Mostrar la receta

**Medida de la Respuesta:** Menos de 3 segundos


***
***

### Escenario #0002 
***

**Descripción:** Yo, como arquitecto de software, quiero que el sistema esté en las plataformas iOS y Android simultáneamente para no desarrollar independientemente en ambas y reducir un 30% de trabajo

**Afecta:** Delivery, Extensibilidad,   Portabilidad

**Origen del Estimulo:** Arquitecto de software

**Estimulo:** Usar ambiente híbrido

**Entorno:** Desarrollo de la aplicación

**Artefacto:** Sistema en general

**Respuesta:** Facilidad de desarrollo

**Medida de la Respuesta:** Reduce el tiempo de desarrollo en un 30%

***
***

### Escenario #0003 

***

**Descripción:** Yo, como usuario final de la aplicación, quiero entender y manejar fácilmente la aplicación en menos de media hora.

**Afecta:** Usabilidad

**Origen del Estimulo:** Usuario final

**Estimulo:** Manejo de app

**Entorno:** Circunstancias normales

**Artefacto:** Capa de presentación

**Respuesta:** Entorno fácil de manejar

**Medida de la Respuesta:** Aprendizaje en menos de 30 minutos


***
***


### Escenario #0004

***

**Descripción:** Yo como usuario quiero hacer login en la aplicación, para poder acceder en el sistema con mi usuario y usar algunos de los servicios que ofrece la aplicación, en condiciones normales debe acceder en menos de 3 segundos

**Afecta:** Seguridad, Confiabilidad, Usabilidad, Escalabilidad, desempeño

**Origen del Estimulo:** Usuario

**Estimulo:** Log in

**Entorno:** Condiciones normales

**Artefacto:** Base de datos de usuarios

**Respuesta:** Acceder al sistema

**Medida de la Respuesta:** En menos de 3 segundos

***
***

### Escenario #0005

***

**Descripción:** Yo, como administrador del sistema, quiero que mi aplicación tenga actualizaciones regulares, para mantener el sistema actualizado y con pocos errores. Las actualizaciones, en condiciones normales, serán cada 15 días

**Afecta:** Mantenibilidad, Seguridad, Usabilidad

**Origen del Estímulo:** Administrador del sistema

**Estímulo:** Actualizaciones

**Entorno:** Condiciones normales

**Artefacto:** El sistema en general

**Respuesta:** Actualizaciones

**Medida de la Respuesta:** Cada 15 días

### Funcionalidades significativas

En nuestro sistema hay dos funcionalidades que son significativas arquitectónicamente es decir, parte de nuestra arquitectura gira en torno a estas dos funcionalidades. Las dos funcionalidades arquitectónicamente significativas son:

* **Publicar receta:** Esta es una funcionalidad significativa porque es el núcleo de nuestro negocio. Además de publicar la receta, el usuario tiene la opción de ofrecer publicidad o no, y la publicidad que se ofrece será de productos que tiene la receta, por esto la arquitectura de nuestro sistema está construida en torno a esta funcionalidad.

* **Ofrecer publicidad:** Esta funcionalidad le permite a los supermercados interesados ofrecer sus productos en algunas recetas seleccionadas o patrocinar a algunos usuarios que ellos seleccionen.

Al juntar las funcionalidades de ofrecer publicidad y de publicar recetas, se tomaron decisiones para hacer mejor nuestro sistema como, por ejemplo, sin la funcionalidad de ofrecer publicidad las operaciones que haría el usuario serian solo búsquedas en la base de datos, por lo que la capa de negocios seria inútil; al tener en cuenta la funcionalidad ofrecer publicidad observamos que podíamos separar nuestro sistema en 3 capas significativas (presentación, negocio y datos) y no 2 capas como se tenía pensado antes.
