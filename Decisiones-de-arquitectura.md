Las siguientes son algunas de las decisiones de arquitectura tomadas teniendo en cuenta los atributos de calidad más significativos de nuestro sistema.

### Desempeño
* En nuestro sistema queremos que los usuarios puedan acceder rápidamente a las recetas y los usuarios más populares, por esto vamos a guardar estas recetas y estos usuarios en cache. Esto nos permite disminuir los tiempos de espera de los usuarios para acceder a estas recetas o estos usuarios.
* Tendremos varios servidores replicados. La carga de estos servidores es distribuida por un balanceador de carga que utiliza round robin para distribuir la carga entre los diferentes servidores. Esto nos permite que la carga que tiene cada servidor sea menor y, gracias a esto, disminuir los tiempos de respuesta que experimenta el usuario final con cualquier interacción que tenga con el sistema

### Escalabilidad
* Tendremos varios servidores replicados. La carga de estos servidores es distribuida por un balanceador de carga que utiliza round robin para distribuir la carga entre los diferentes servidores, lo que nos permite tener una cantidad mucho mayor de usuarios concurrentes que la que tendríamos si tuviéramos solo un servidor

### Disponibilidad
* Al tener varios servidores replicados (mencionado anteriormente), al o estar disponible uno de los servidores (por ejemplo por fallos o mantenimientos), hay todavía varios servidores disponibles para los usuarios, lo que permite que el tiempo que está disponible nuestra aplicación sea mucho mayor. 

### Capacidad de pruebas
* Nuestro sistema está basado en arquitectura por capas. Gracias a las distinciones entre las capas de negocio, presentación y datos, las pruebas que necesita el sistema se simplifican; ya que las pruebas pueden ser específicas para cada capa y para funcionalidades específicas, lo que facilita la codificación de algunas de estas pruebas.

### Usabilidad
* Vamos a utilizar el framework ionic para la versión móvil del sistema y Bootstrap para la versión web del sistema, esto facilita el desarrollo de una interfaz de usuario que se vea bien y sea fácil de usar. Esto nos ayuda a disminuir el tiempo que necesita el usuario para aprender a usar la aplicación y mejorar su nivel de satisfacción.

### Mantenibilidad
* Al desarrollar la aplicación usando como patrón principal la arquitectura por capas, si se requiere hacer un cambio en alguna funcionalidad específica, solo hay que hacer el cambio a la o las capas que son afectadas por esta funcionalidad. Gracias a esto, cuando hay cambios en una capa, no necesariamente hay cambios en los demás, por esto es más fácil hacer correcciones de bugs o actualizaciones al sistema usando la arquitectura por capas.

