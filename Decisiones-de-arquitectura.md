Las siguientes son algunas de las decisiones de arquitectura tomadas teniendo en cuenta los atributos de calidad mas significativos de nuestro sistema.

### Desempeño
* En nuestro sistema queremos que los usuarios puedan acceder rapidamente a las recetas y los usuarios mas populares, por esto vamos a guardar estas recetas y estos usuarios en cache. Esto nos permite disminuir los tiempos de espera de los usuarios para acceder a estas recetas o estos usuarios.
* Tendremos varios servidores replicados. La carga de estos servidores es distribuida por un balanceador de carga que utiliza round robin para distribuir la carga entre los diferentes servidores. Esto nos permite que la carga que tiene cada servidor sea menor y, gracias a esto, disminuir los tiempos de respuesta que experimenta el usuario final con cualquier interaccion que tenga con el sistema

### Escalabilidad
* Tendremos varios servidores replicados. La carga de estos servidores es distribuida por un balanceador de carga que utiliza round robin para distribuir la carga entre los diferentes servidores, lo que nos permite tener una cantidad mucho mayor de usuarios concurrentes que la que tendriamos si tuvieramos solo un servidor

### Disponibilidad
* Al tener varios servidores replicados (mencionado anteriormente), al o estar disponible uno de los servidores (por ejemplo por fallos o mantenimientos), hay todavia varios servidores disponibles para los usuarios, lo que permite que el tiempo que esta disponible nuestra aplicacion sea mucho mayor. 

### Capacidad de pruebas
* Nuestro sistema esta basado en arquitectura por capas. Gracias a las distinciones entre las capas de negocio, presentacion y datos, las pruebas que necesita el sistema se simplifican; ya que las pruebas pueden ser especificas para cada capa y para funcionalidades especificas, lo que facilita la codificacion de alguas de estas pruebas.

### Usabilidad
* Vamos a utilizar el framework ionic para la version movil del sistema y bootstrap para la version web del sistema, esto facilita el desarrollo de una interfaz de usuario que se vea bien y sea facil de usar. Esto nos ayuda a disminuir el tiempo que necesita el usuario para aprender a usar la aplicacion y mejorar su nivel de satisfaccion.

### Mantenibilidad
* Al desarrollar la aplicacion usando como patron principal la arquitectura por capas, si se requiere hacer un cambio en alguna funcionalidad especifica, solo hay que hacer el cambio a la o las capas que son afectadas por esta funcionalidad. Gracias a esto, cuando hay cambios en una capa, no necesariamente hay cambios en los demas, por esto es mas facil hacer correcciones de bugs o actualizaciones al sistema usando la arquitectura por capas.

