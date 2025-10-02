Introducción


El presente proyecto consiste en el desarrollo de un Sistema de Gestión de Reservas para un Hotel, implementado en Python bajo los principios de Programación Orientada a Objetos (POO) y aplicando la metodología ágil Scrum.

El objetivo principal es crear una aplicación funcional en consola que permita administrar de manera eficiente las reservas de habitaciones, la información de los clientes, la gestión de pagos y el control del estado de las habitaciones (disponible, ocupada o en mantenimiento).

El sistema está diseñado para ser modular, reutilizable y fácilmente extensible, garantizando la correcta separación de responsabilidades. Para ello, se definen distintos módulos que cubren las funcionalidades principales:

Reservas


Clientes


Habitaciones


Pagos

La implementación se llevará a cabo en equipos de cuatro integrantes, trabajando de forma colaborativa mediante GitHub para el control de versiones, gestión de tareas y validación del código. Se realizarán tres sprints de cinco días cada uno, asegurando entregables funcionales e incrementales, acompañados de su respectiva documentación técnica y pruebas automatizadas.

En conclusión, este proyecto no solo busca entregar un sistema operativo para la gestión hotelera, sino también fortalecer las competencias en desarrollo colaborativo, metodologías ágiles, POO y buenas prácticas de programación en entornos reales de trabajo.

Objetivos Generales

1. Desarrollar un sistema de gestión de reservas para un hotel implementado en Python, aplicando principios de programación orientada a objetos (POO) para garantizar modularidad, reutilización y claridad en el código.

2. Implementar una solución funcional en consola que permita administrar clientes, habitaciones, reservas y pagos de manera centralizada, eficiente y confiable.

3. Aplicar la metodología ágil Scrum en el proceso de desarrollo, asegurando la entrega incremental de funcionalidades, el trabajo colaborativo en equipo y la mejora continua.

4. Fortalecer las competencias técnicas y de trabajo en equipo de los participantes, a través del uso de control de versiones en GitHub, pruebas automatizadas, documentación técnica y buenas prácticas de desarrollo de software.

Objetivos Específicos

1. Diseñar la arquitectura del sistema aplicando principios de Programación Orientada a Objetos (encapsulamiento, herencia, polimorfismo y composición), garantizando modularidad y reutilización de código.

2. Implementar el módulo de Reservas que permita la creación, modificación, consulta y cancelación de reservas de habitaciones, validando la disponibilidad en tiempo real.

3. Desarrollar el módulo de Clientes para el registro, actualización y consulta de información de los huéspedes, centralizando su historial de reservas.

4. Construir el módulo de Habitaciones que gestione su disponibilidad en tiempo real, clasificación por tipo, tarifa y estado (disponible, ocupada, en mantenimiento).

5. Programar el módulo de Pagos que procese transacciones de manera simulada, valide métodos de pago, registre estados y genere confirmaciones automáticas.

6. Realizar pruebas de integración en consola que validan el correcto funcionamiento de los módulos y su interacción dentro del sistema.

7. Aplicar la metodología ágil Scrum durante el desarrollo del proyecto, asegurando entregables funcionales e incrementales en tres sprints de cinco días cada uno.

8. Generar la documentación técnica del sistema, explicando la arquitectura, clases, métodos principales y casos de prueba implementados.

Historias de Usuario

Módulo Reservas

1. HU-01
Como cliente quiero crear una reserva de habitación para asegurar mi alojamiento en las fechas deseadas.

2. HU-02
Como cliente quiero modificar la fecha de mi reserva para ajustarla en caso de cambios en mis planes.

3. HU-03
Como cliente quiero cancelar mi reserva para liberar la habitación y no generar costos adicionales.



Módulo Clientes

4. HU-04
Como cliente quiero registrarme en  nuevo cliente en el sistema para tener un historial de sus reservas y datos de contacto.

5. HU-05
Como cliente quiero consultar los datos de un cliente existente para gestionar sus reservas de forma más rápida y precisa.

Módulo Habitaciones

6. HU-06
Como cliente quiero consultar la disponibilidad de habitaciones en tiempo real para ofrecer opciones al cliente sin riesgo de duplicar reservas.

7. HU-07
Como cliente quiero clasificar las habitaciones por tipo, tarifa y estado para optimizar la gestión del inventario y los precios.

8. HU-08
Como cliente quiero marcar una habitación en mantenimiento para evitar que sea reservada durante ese periodo.

Módulo Pagos

9. HU-09
Como cliente quiero realizar el pago de mi reserva mediante diferentes métodos (tarjeta, efectivo, etc.) para confirmar mi alojamiento.

10. HU-10
Como cliente quiero validar el estado del pago de una reserva para asegurar que el proceso se completó correctamente.

11. HU-11
Como cliente quiero obtener un historial de pagos procesados para llevar un control financiero del hotel.

[12. HU](http://12.hu/)-12
Como cliente quiero recibir un comprobante del pago realizado (digital o físico) para tener constancia de mi transacción.

[13. HU](http://13.hu/)-13
Como cliente quiero solicitar la cancelación o reembolso de un pago en caso de anular mi reserva para recuperar mi dinero de manera segura.

Modulo Recepcionista

14. HU-14
como recepcionista, quiero verificar que el cliente esté registrado en el sistema, para confirmar su reserva y poder atenderlo adecuadamente.

15. HU-15
como recepcionista, quiero consultar y actualizar los datos de un cliente del sistema para mantener la información correcta y actualizada 

[16. HU](http://14.hu/)-16
como recepcionista, quiero verificar el estado de las habitaciones (por ejemplo. libres, ocupadas o en mantenimiento) para asignarlas de manera correcta y eficiente a los clientes y brindarle una mayor comodidad.

17.  HU-17
como recepcionista, quiero seleccionar un cliente y asignarle una habitación disponible, para registrar su ingreso de manera rápida y organizada


Módulo General  del Sistema

18.  HU-18
Como cliente quiero tener un sistema centralizado de reservas, clientes, habitaciones y pagos para gestionar el hotel de manera más eficiente.

19.  HU-19
Como cliente del sistema quiero interactuar mediante una interfaz de consola clara y sencilla para realizar las operaciones sin complicaciones.

Requerimientos Funcionales

[1.](http://1.el/) [El](http://1.el/) sistema debe permitir el registro de reservas con fechas deseadas por el cliente.
	
[2. El](http://2.el/) sistema debe permitir modificar las fechas de las reservas en caso de algún inconveniente.


[3. El](http://3.el/) sistema debe permitir cancelar mi reserva para liberar la habitación y no generar costos adicionales.


[4. El](http://4.el/) sistema debe permitir registrar un nuevo cliente en él para tener un historial de sus reservas y datos de contacto.


[5. El](http://5.el/) sistema debe permitir consultar los datos de un cliente existente para gestionar sus reservas de forma más rápida y precisa.


6[. El](http://5.el/) sistema debe permitir consultar la disponibilidad de habitaciones en tiempo real para ofrecer opciones al cliente sin riesgo de duplicar reservas.



7[. El](http://5.el/) sistema debe permitir clasificar las habitaciones por tipo, tarifa y estado para optimizar la gestión del inventario y los precios.

8[. El](http://5.el/) sistema debe permitir marcar una habitación en mantenimiento para evitar que sea reservada durante ese periodo.

9[. El](http://5.el/) sistema debe permitir  realizar el pago de mi reserva mediante diferentes métodos (tarjeta, efectivo, etc.) para confirmar mi alojamiento.

10[. El](http://5.el/) sistema debe permitir validar el estado del pago de una reserva para asegurar que el proceso se completó correctamente.

11. [El](http://5.el/) sistema debe permitir obtener un historial de pagos procesados para llevar un control financiero del hotel.

12[. El](http://5.el/) sistema debe permitir  un sistema centralizado de reservas, clientes, habitaciones y pagos para gestionar el hotel de manera más eficiente

13[. El](http://5.el/) sistema debe permitir interactuar mediante una interfaz de consola clara y sencilla para realizar las operaciones sin complicaciones.

Conclusión
El proyecto desarrolla un sistema de gestión de reservas para un hotel utilizando Python y programación orientada a objetos. A través de un enfoque ágil con Scrum, se entrega un sistema funcional que gestiona reservas, clientes, habitaciones y pagos de manera eficiente. Este proyecto no solo cumple con los requerimientos del hotel, sino que también mejora las habilidades técnicas y de trabajo en equipo de los participantes.