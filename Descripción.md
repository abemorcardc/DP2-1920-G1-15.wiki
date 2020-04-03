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
* Un cliente no puede tener más de tres citas pendientes.

* Un cliente no puede anular una cita a menos de 24 horas de que esta tenga lugar.

* Un mecánico no puede tener 2 o más citas programadas el mismo día a la misma hora.

* Un vehículo cuyo kilometraje sea superior a 80.000Km, aumenta el precio de solucionar cualquier avería en un 5%.

* El tiempo de una cita no debe ser menor a 10 minutos, solo se puede modificar si ya ha sido finalizada.

* Un mecánico no puede tener asignado más de 10 averías no reparadas en los últimos 30 días.

* Un vehículo no puede tener más de una cita en el mismo día.
