# Detalles de las historias de usuario

## Cliente lista sus citas: Abraham y David
Como cliente quiero poder listar mis citas, para poder ver el estado y la fecha de éstas.
* Escenario positivo:
El cliente accede a la lista de sus citas desde la cual puede comprobar si han sido aceptadas y las fechas de esas citas.
* Escenario negativo:
El cliente intenta listar las citas de otro cliente.

## Cliente muestra una cita: Abraham y David
Como cliente quiero poder mostrar los detalles de mis citas, podrá observar la fecha, una descripción del motivo de la cita, si es urgente, el tipo de cita, el coste, la duración, si ha sido aceptada y el mecánico que la realizará.
* Escenario positivo:
El cliente selecciona una de las citas de su lista de citas y podrá observar fecha 04/05/2020, "quiero cambiar la llanta de la rueda", no es urgente, la cita es para preparar la itv, coste y duración 0 porque no se ha realizado, está pendiente de aceptación y el mecánico pendiente de asignación.
* Escenario negativo:
El cliente intenta acceder a los detalles de una cita que no es suya.
* Escenario negativo:
El cliente intenta acceder a los detalles de una cita que no existe.

## Cliente crea cita: Abraham y David
Como cliente quiero poder crear citas, para poder ir al taller cierta fecha con la confianza de que habrá un mecánico disponible que me atenderá.
* Escenario positivo:
El cliente crea una cita proporcionando la fecha, una descripción, si es urgente, el tipo de cita y un vehículo propio que será requerida en un formulario.
* Escenario negativo:
El cliente intenta crear una cita con una fecha pasada.
* Escenario negativo:
El cliente intenta crear una cita que no tiene asignada un vehículo, por lo que se le redirije al formulario.
* Escenario negativo:
El cliente intenta crear una cita que tiene algún campo vacío, por lo que se le redirije al formulario.
* Escenario negativo:
El cliente intenta crear una cita que tiene la fecha y/u hora en un formato incorrecto, por lo que se le redirije al formulario.

## Cliente cancela cita: Abraham y David
Como cliente quiero poder cancelar una cita, para tener la posibilidad de anularla en caso de no poder asistir a la cita por algún imprevisto.
* Escenario positivo:
El cliente decide cancelar su cita, y como lo hace con un tiempo de antelación adecuada la elimina sin problema.
* Escenario negativo:
El cliente decide cancelar su cita, pero como lo hace a menos de 24H de su cita, el sistema no le deja cancelar su cita.
* Escenario negativo:
El cliente intenta cancelar una cita de otro usuario, pero el sistema se lo impide.

## Cliente lista sus vehículos: Javier y Abel
Como cliente quiero poder listar todos mis vehículos para saber los vehículos que puedo llevar al taller.
* Escenario positivo:
Un cliente se mete en su lista de vehículos y obtiene todos sus vehículos.
* Escenario negativo:
Un cliente se mete en su lista de vehículos, pero no ha creado ninguno y no puede acceder a su lista.

## Cliente muestra vehículo: Javier y Abel
Como cliente quiero poder ver con detalle mi vehículo para saber en todo momento las características que posee.
* Escenario positivo:
Un cliente se mete en los detalles de su vehículo y ve es una furgoneta, matrícula 4738DMM citroen, 250000 km y fecha de matriculación de 14/03/2010.
* Escenario negativo:
Un cliente se mete en los detalles de un vehículo que no es suyo, pero el sistema le deniega el acceso.

## Cliente añade vehículo: Javier y Abel
Como cliente quiero poder añadir un vehículo para poder obtener una cita para éste.
* Escenario positivo:
Un cliente crea un vehículo con matrícula, modelo, kilometraje, tipo de vehículo y fecha de matriculación correctos y se añade forma exitosa.
* Escenario negativo:
Un cliente intenta crear un vehículo pero le falta la matrícula y el sistema no se lo permite.
* Escenario negativo:
Un cliente intenta crear un vehículo que tiene errores en algunos de los campos, por lo que se le redirije al formulario.

## Cliente actualiza vehículo: Javier y Abel
Como cliente quiero poder actualizar mi vehículo para poder modificar los datos de éste.
* Escenario positivo:
Un cliente accede a los datos de su vehículo, los modifica de forma adecuada y el sistema actualiza el vehículo.
* Escenario negativo:
Un cliente intenta actualizar un vehículo con el kilometraje negativo y el sistema le impide realizar la modificación.
* Escenario negativo:
Un cliente intenta actualizar un vehículo que no es suyo, por lo que el sistema se lo impide.
* Escenario negativo:
Un cliente intenta actualizar un vehículo que tiene errores en algunos de los campos, por lo que se le redirije al formulario.

## Cliente da de baja vehículo: Javier y Abel
Como cliente quiero poder dar de baja mi vehículo del sistema para poder quitar de mi perfil vehículos que ya no me pertenecen.
* Escenario positivo:
El cliente vende su vehículo y lo da de baja de manera exitosa.
* Escenario negativo:
El cliente intenta dar de baja un vehículo que no le pertenece y por lo tanto, no puede realizar esta operación.

## Mecánico lista sus citas: Flor y Ángel
Como mecánico quiero poder listar todas sus citas para conocer cuando tengo que atender una cita.
* Escenario positivo:
El mecánico quiere saber si tiene que atender una cita al día siguiente a una determinada hora y al listar, le sale todas las citas.
* Escenario negativo: 
El mecánico intenta listar las citas buscando de otro mecánico, pero no puede hacerlo.

## Mecánico muestra una cita: Flor y Ángel
Como mecánico quiero mostrar todos los detalles una cita para conocer todos los detalles de ésta, como la descripción,la hora a la que se realiza, el tipo, el coste, el tiempo de cita, el vehículo asignado, el estado de la cita y si es urgente.
* Escenario positivo: 
El mecánico quiere ver todos los detalles de una cita y al mostrarla ve que está acordada la cita el lunes a las 12:30, el vehículo no arranca, el tiempo de 5 minutos, un coste asociado, muy urgente, coche con 200000 km, es una cita pendiente y de reparación.
* Escenario negativo:
El mecánico intenta ver los detalles de una cita que no es suya y no puede porque no tiene acceso.

## Mecánico actualiza cita: Flor y Ángel
Como mecánico quiero actualizar una cita para modificar datos de ésta.
* Escenario positivo:
Al mecánico le surge un imprevisto y no puede atender la cita, así que modifica la fecha de la cita.
* Escenario negativo: 
Un mecánico introduce una fecha pasada por lo que la cita no se actualiza.
* Escenario negativo: 
Un mecánico intenta acceder al formulario de actualización de una cita que no tiene asignada, por lo que el sistema se lo impide.

## Mecánico lista todas las averías de un vehículo: Flor y Ángel
Como mecánico quiero poder listar todas las averías de un vehículo para conocer cuántos defectos tiene el vehículo.
* Escenario positivo:
El mecánico obtiene una lista de todas las averías de un vehículo con nombre de la avería, descripción, complejidad, si está reparada, el vehículo dañado y la cita correspondiente.
* Escenario negativo:
Un mecánico intenta listar las averías de un vehículo del que se encarga otro mecánico, por lo que el sistema se lo impide.
