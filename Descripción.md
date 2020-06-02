# Descripción de la página web a desarrollar

Nuestra página web trata de un taller de mecánica ficticio llamado “Talleres Paco”.
En ella, el usuario podrá añadir sus vehículos y pedir cita para que éstos sean revisados.
Los mecánicos que asistan a dichas citas podrán asociar las averías que hayan encontrado en el vehículo a esas citas.
De este modo, un cliente podrá ver qué averías presentan sus vehículos, cuando fueron detectadas, si han sido arregladas, … etc.

## Entidades involucradas en la aplicación web:
* Cliente
* Vehículo
* Avería
* Cita
* Mecánico

## Diagrama de clases
[Diagrama](https://drive.google.com/file/d/171qdq2qYtiYZGNU95VdJor9reqV4swFc/view?usp=sharing)

### Reglas de negocio
* Un cliente no puede cancelar una cita si el estado de la cita no es pendiente.

* Un mecánico no puede acceder a las citas de otro mecánico.

* Un cliente no puede dar de baja un vehículo que tenga citas pendientes o aceptadas.

