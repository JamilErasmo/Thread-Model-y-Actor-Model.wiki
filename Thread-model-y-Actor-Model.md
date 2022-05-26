## Thread model y Actor Model:

## Modelo de Actores
### Un actor es considerado como una primitiva unidad fundamental también es una idea bastante similar a lo que se hace en programación orientada a objetos: Un objeto recibe un mensaje (llamada de un método) y hace algo dependiendo en que mensaje recibe (que método estamos llamando). 
Propiedades de un Actor: Un actor es un proceso con dirección, la dirección es como envías un mensaje a otro actor, los actores pueden tener varias direcciones o una única dirección, así mismo puedes asignar una sola dirección a varios actores, de esta forma es posible satisfacer las demandas de tráfico si un actor no es suficiente.
Un actor tiene las siguientes tareas:
### Almacenar Información.
### Recibir mensajes de otros actores.
### Enviar mensajes a otros actores.
### Crear actores hijos.
### Los actores solamente pueden procesar un mensaje a la vez, es por ello por lo que puede ser muy útil crear varios actores a una dirección, como otro punto favorable los actores son capaces de crear actores hijos, en el caso de que un hijo tarde un tiempo del esperado, un actor padre puede enviar un mensaje a ese actor hijo para que lo reciba cuando se acabe de crear.

