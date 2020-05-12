# Detalles de las historias de usuario
## Mecánico muestra avería: Abraham y David
Como mecánico quiero poder ver en detalle una avería concreta de un vehículo para controlar el estado del vehículo.
* Escenario positivo:
Se muestra una avería con descripción, estado de la reparación, cita donde se detectó, vehículo correspondiente y mecánico encargado. 
* Escenario negativo:
Un mecánico quiere ver una avería a la cual no está asignado, por lo que no tiene acceso.

## Mecánico crea avería: Abraham y David
Como mecánico quiero crear una avería de un vehículo concretando el nombre, descripción, coste, tiempo, piezas necesarias, complejidad para saber qué tengo que arreglar del vehículo.
* Escenario positivo:
Un mecánico revisa un vehículo en una cita y detecta una avería. Posteriormente pasa a introducir el nombre, descripción, coste, tiempo, piezas necesarias, complejidad de la avería en el ordenador.
* Escenario negativo:
Un mecánico en el formulario de creación deja la nombre en blanco. No se crea la avería ya que es un campo obligatorio.
* Escenario negativo:
Un mecánico intenta crear una avería en una cita asignada a otro mecánico, lo que le bloquea la acción y le lleva a la pantalla de excepción.
* Escenario negativo:
Un mecánico intenta crear una avería con uno de los datos negativos. Redirije al formulario de nuevo para corregir los datos.

## Mecánico modifica avería: Javier y Abel
Como mecánico quiero modificar la avería de un vehículo para actualizar el estado de ésta.
* Escenario positivo:
El mecánico modifica alguno de los atributos de una avería. Por ejemplo, modifica las piezas necesarias para la reparación.
* Escenario negativo:
Un mecánico intenta modificar una avería asociada a otro mecánico.

## Cliente lista averías: Flor y Ángel
Como cliente quiero poder listar las diversas averías que pueda tener mi vehículo, para poder saber cuántas son y cuales son.
* Escenario positivo:
El cliente está interesado en ver las averías de su vehículo, y al listar las averías le salen dos.
* Escenario negativo:
El cliente no tiene ningún coche asociado, por lo tanto, no puede listar las averías de ninguno ya que no tiene coches asociados.