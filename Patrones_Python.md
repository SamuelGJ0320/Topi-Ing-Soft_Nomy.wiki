## Problema

En el proyecto escogido se realizaban embedings para encontrar los mejores restaurantes para mostrar en el template por medio de la similitud del coseno. Todo este proceso se realizaba únicamente en la vista de restaurante, lo que ocasionaba que el código fuera difícil de modificar y poco reutilizable, ya que si posteriormente se requiere que otra vista implemente también los embedings se debe reescribir todo el código lo que no sigue los patrones DRY y ETC.

## Solución

Para solucionar estos problemas se creó un nuevo archivo llamado ***strategy*** por el nombre del