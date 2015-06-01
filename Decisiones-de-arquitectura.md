Las siguientes son algunas de las decisiones de arquitectura tomadas teniendo en cuenta los atributos de calidad mas significativos de nuestro sistema.

### Desempeño
* En nuestro sistema queremos que los usuarios puedan acceder rapidamente a las recetas y los usuarios mas populares, por esto vamos a guardar estas recetas y estos usuarios en cache. Esto nos permite disminuir los tiempos de espera de los usuarios para acceder a estas recetas o estos usuarios.
* Tendremos varios servidores replicados. La carga de estos servidores es distribuida por un balanceador de carga que utiliza round robin para distribuir la carga entre los diferentes servidores. Esto nos permite que la carga que tiene cada servidor sea menor y, gracias a esto, disminuir los tiempos de respuesta que experimenta el usuario final con cualquier interaccion que tenga con el sistema

### Escalabilidad
* Tendremos varios servidores replicados. La carga de estos servidores es distribuida por un balanceador de carga que utiliza round robin para distribuir la carga entre los diferentes servidores, lo que nos permite tener una cantidad mucho mayor de usuarios concurrentes que la que tendriamos si tuvieramos solo un servidor

### Disponibilidad
* Al tener varios servidores replicados (mencionado anteriormente), al fallar uno de los servidores; hay todavia varios servidores disponibles para los usuarios

### Capacidad de pruebas
* Nuestro sistema esta basado en arquitectura por capas. Gracias a las distinciones entre las capas de negocio, presentacion y datos, las pruebas que necesita el sistema se simplifican

### Usabilidad
* Vamos a utilizar el framework ionic para la version movil del sistema y bootstrap para la version web del sistema.

### Mantenibilidad
* Al usar la arquitectura por capas, es mas facil hacer cambios a alguna capa del sistema sin afectar las otras.

