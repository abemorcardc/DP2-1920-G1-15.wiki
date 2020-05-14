# Detalles de las historias de usuario

## Cliente muestra avería: Abraham y David
Como cliente quiero poder mostrar los detalles de una avería que pueda tener mi vehículo, para poder saber las características de esta, el costo que tiene arreglarla y el estado de la avería.
* Escenario positivo:
El cliente está interesado en ver los detalles de una avería de su vehículo, y al mostrar la avería ve que el coste de arreglarla, el tiempo que se tardará en arreglarla, y que necesitan pedir una pieza para esa reparación, entre otros detalles.
* Escenario negativo:
El vehículo del cliente no tiene ninguna avería asociada, por lo tanto, no puede mostrar los detalles de ninguna avería.

## Mecánico muestra vehículo: Javier y Abel
Como mecánico quiero poder ver todos los detalles de un vehículo afectados por una avería que haya detectado para conocer los detalles de éste.
* Escenario positivo:
Un mecánico accede a un vehículo a partir de una cita.
* Escenario negativo:
Un mecánico intenta acceder a un vehículo con una id que no existe, por lo que el sistema no se lo permite.

## Mecánico muestra Cliente: Flor y Ángel
Como mecánico quiero poder ver la información de un cliente para poder obtener más información acerca de éste.
* Escenario positivo:
Un mecánico se mete en el perfil del cliente con el que tiene una cita próximamente para obtener más información sobre éste.
* Escenario negativo:
Un mecánico trata de acceder al perfil de un cliente con un id que no existe, por lo que el sistema se lo impide.
* Escenario negativo:
Un mecánico trata de acceder al perfil de un cliente con el que no tiene ninguna cita, por lo que el sistema se lo impide.

## Mecánico lista citas pendientes y las acepta: Flor y Ángel
Como mecánico quiero poder ver todas la citas pendientes para poder aceptarlas.
* Escenario positivo:
Un mecánico accede a la lista de citas y se muestran todas las citas que tienen el estado “Pendiente”.
* Escenario negativo:
Un mecánico quiere acceder a la lista de citas con el estado “Realizada” y no se le permite.
