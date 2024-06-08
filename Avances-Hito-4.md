Para el cliente de la financiera hemos identificado los siguientes concerns:
la adición o eliminación de funcionalidades, la seguridad de los datos del usuario y la prevención de fallas

* # Adición o eliminación de funcionalidades:
1. Concern: La capacidad de agregar o eliminar funcionalidades de manera eficiente es muy importante para adaptarse rápidamente a los cambios del mercado y las necesidades del cliente, así logrando un resultado final con mayor modularidad.
2. Impacto en las Decisiones: Esta preocupación requiere una arquitectura flexible y extensible. Es fundamental diseñar el sistema con modularidad para que nuevas funcionalidades puedan ser añadidas o eliminadas sin afectar otros componentes del sistema.
3. Acciones Necesarias: el diseño actual no es lo suficientemente modular, se necesita una reestructurar el código para mejorar la cohesión y reducir el acoplamiento entre componentes. 

* # Seguridad de los datos del usuario:
1. Concern: La seguridad de los datos sensibles del usuario es uno de los aspectos más importantes para la financiera, donde una violaciones de seguridad podría significar la perdida de la credibilidad de la empresa y posibles acciones legales en su contra.

2. Impacto en las Decisiones: La arquitectura se debe enfocar en la encriptación de datos y el uso de sistemas de autenticación. También es importante realizar pruebas de seguridad.

3. Acciones Necesarias: El diseño actual ya posee implementados los aspectos de encriptación de datos y monitoreos de seguridad, por lo que se tendría que añadir un sistema de autenticación para los usuarios.


* # Prevención de fallas:
1. Concern: Mantener la disponibilidad del sistema y prevenir fallas es esencial para garantizar que los servicios de la financiera estén siempre disponibles para el usuario.

2. Impacto en las Decisiones: La arquitectura integrar pruebas para la identificación de errores, mecanismos de redundancia y gestión de errores para mantener la continuidad del servicio. 

3. Acciones Necesarias: El diseño actual posee un mecanismo para la identificación de errores, por lo que faltaría implementar elementos para la gestión de errores o redundancia para asegurar que el usuario no se encuentre con un error o que la pagina no se caiga una vez en línea.

## Compromisos y Riesgos Potenciales

* # Trade-offs:

1. Modularidad vs. Complejidad: Mejorar el modularidad puede aumentar la complejidad del diseño. Se debe encontrar un equilibrio entre hacer el sistema más flexible y mantenerlo simple para evitar futuros problemas.

2. Seguridad vs. Usabilidad: Aumentar las medidas de seguridad puede afectar la usabilidad del sistema, ya que los usuarios pueden enfrentar más barreras para acceder a las funcionalidades del sistema. Es crucial equilibrar la seguridad con una experiencia de usuario fluida.

3. Disponibilidad vs. Costos: Asegurar una alta disponibilidad a menudo requiere sistemas de seguridad costosos, lo que aumentaría significativamente los gastos. Se debe hacer un compromiso entre el nivel de disponibilidad deseado y las restricciones presupuestarias.

* # Riesgos Potenciales:
1. Sobre-ingeniería: Intentar abordar todas las preocupaciones de manera integral puede llevar a un sistema excesivamente complejo, aumentando la dificultad de mantenimiento y el potencial de errores.

2. Bajo Rendimiento: Enfocarse demasiado en el modularidad podría resultar en un sistema que no cumpla con otros requisitos críticos, como el rendimiento o la seguridad, especialmente bajo condiciones de alta carga o ataques de seguridad.

# Iteracion HUs

Haciendo un análisis del hito 2 y 3, desarrollamos la HU 6 y 5 para implementarla en la plataforma de la financiera, estas historias de usuario estan correctamente implementadas en nuestro sistema y son coherente con nuestra visión de arquitectura para seguridad, modularidad y disponibilidad, ya que funciona con normalidad y no presento vulnerabilidades a la hora de ser testeada su implementación. Además, por medio de las pruebas pudimos corroborar el normal funcionamiento de las HU 2, 3, 5 y 6.
Por estos motivos para esta entrega no pudimos justificar cambios al código provenientes del análisis de los hitos precedentes o por medio de las pruebas testeo, por lo que, decidimos comenzar la implementación de las HU 4, siguiendo con nuestra visión de arquitectura, pero estos cambios por ahora son superficiales y todavía no logramos un desarrollo completo de estas funcionalidades


