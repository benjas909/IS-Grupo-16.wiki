## Descripción del problema original

El problema original que busca abordar este proyecto estaba dado por la Financiera La Clave, y tenía relación con la gestión de solicitudes de préstamos en UF.
Este tipo de solicitudes eran procesadas a mano por los analistas del área de ventas, causando una sobrecarga de trabajo y errores de cálculos debido al uso de valores erróneos de UF, conllevando también dificultades en la validación de los datos.
Además, se tenía un sistema de simulación de créditos, pero este no permitía ingresar al sistema de manera automática dichas simulaciones.
Por otro lado, no se contaba con un sistema para derivar las solicitudes a los supervisores de la financiera, por lo que se tenía que hacer de manera manual.

Para abordar este problema, se propuso desarrollar un sistema que permita realizar los procesos antes mencionados de manera rápida y confiable, haciendo uso de la API que ofrece la Comisión del Mercado Financiero.

## Evaluación de estados Alpha

### Stakeholders 

![image](https://github.com/benjas909/IS-Grupo-16/assets/91402606/c02367ef-59ac-4585-aecb-fdfde9a75dfb)

En el alpha de stakeholders el software no quedó listo para el deployment, ya que faltó implementar totalmente el login y los permisos para ver cada vista según el nivel de administrador de cada cuenta.

### Opportunity
 
![image](https://github.com/benjas909/IS-Grupo-16/assets/91402606/37544931-e5e1-42a6-9be6-9819a3bf9fd1)

En ningún momento del proyecto se hizo un análisis cuantitativo sobre los beneficios del desarrollo del software, solo se sabía que había una oportunidad de mejorar los tiempos de trabajo automatizando el llenado de datos pero no fue medido cuanto más eficiente sería.


### Software system

![image](https://github.com/benjas909/IS-Grupo-16/assets/91402606/6d66417c-c858-459e-b354-cfaf1fb2bfec)

En ningún momento se hizo un análisis de riesgos respecto al sistema, solo se siguieron los lineamientos de las entregas propuestas por el profesor.


### Work

![image](https://github.com/benjas909/IS-Grupo-16/assets/91402606/d446ccb1-e099-442d-b13e-ccfdc62805c5)

No existía una persona o entidad clara que fuera a poner el capital para la implementación del sistema desarrollado.

### Way of working

![image](https://github.com/benjas909/IS-Grupo-16/assets/91402606/92dd730f-2b56-4128-9941-97ffceddaf6d)

En general, consideramos que para los puntos que aplican al trabajo realizado por nostros, cumplimos con lo definido en cada etapa.

### Team 

![image](https://github.com/benjas909/IS-Grupo-16/assets/91402606/3100f094-b8c5-48be-966c-ee026ce4d55c)

No se minimizó intencionalmente el rework y el backtracking, hubieron situaciones en que hubo que corregir las vistas porque no se planeó previamente la implementación del sistema de permisos.

### Requirements

![image](https://github.com/benjas909/IS-Grupo-16/assets/91402606/f5820a91-e6c1-4d57-9ae2-a0ecf3e899b9)

En ningún momento se analizaron las restricciones respecto, tiempo, recursos o el rendimiento del software, solo se buscó lograr los requisitos propuestos por los lineamientos de las entregas.


## Riesgos identificados

### Vulnerabilidad de las contraseñas:
Las contraseñas son vulnerables a ataques de fuerza bruta y “phishing”, lo que puede comprometer la seguridad de los datos de los clientes y del sistema de la financiera.

- **Impacto:** Alto

- **Probabilidad de ocurrencia:** media.

- **Medidas de mitigación:** implementar algoritmos de encriptación complejos y hashing para almacenar las contraseñas, verificación de 2 factores.

- **Estado de riesgo:** activo y no mitigado.




### Poco espacio en la base de datos
La falta de espacio en la base de datos puede provocar fallos en la aplicación y la
pérdida de información, lo que afectará la integridad del sistema.

- **Impacto:** Medio.

- **Probabilidad de ocurrencia:** Medio.

- **Medidas de mitigación:** Aumentar el tamaño de la base de datos e implementar métodos de limpieza de datos obsoletos.

- **Estado del riesgo:** Activo y no mitigado.


### Duplicados en la base de datos debido a consultas simultáneas
Si dos consultas se ejecutan simultáneamente  puede provocar la creación de duplicados en la base de datos, lo que afectaría la integridad de los datos.

- **Impacto:** Medio.

- **Probabilidad de ocurrencia:** Bajo.

- **Medidas de mitigación:** Implementar mecanismos de control de concurrencia, como transacciones para evitar duplicados. 

- **Estado del riesgo:** Activo y no mitigado.
	

## Alphas más prioritarios

### Software System
Esta categoría engloba lo que sería el producto en sus distintas fases, por lo que es clave. Hay algunos puntos en los otros alphas de los que se puede prescindir o incluso podrían cambiar, como por ejemplo, si el producto se desarrollara para un cliente genérico, atacando un problema que se sabe que tiene más de una empresa, a diferencia de los puntos de Software System que son claves para el correcto funcionamiento del producto.
Además, en el caso específico de nuestro proyecto existen ambigüedades en algunas definiciones, requerimientos, etc. Por lo que, en lo que mejor podemos evaluar y ver resultados, es en este alpha.
Para alcanzar la siguiente etapa, es necesario realizar una evaluación de riesgos y estudiar el hardware en el que se instalaría el software. 

### Requirements
Esta categoría establece la problemática que se quiere atacar y las condiciones que se deben cumplir para que la solución cumpla con su fin. Una correcta definición de los requerimientos permitirá de manera más eficiente: establecer casos de prueba en etapas tempranas de desarrollo, evitar correcciones tardías que se traducirían en altos costos de tiempo de desarrollo, obtener una vista del dominio del dominio y lo que espera cómo solución el cliente cercanas a las del mismo.
En general, las restricciones no están identificadas, por lo que para avanzar al siguiente estado es necesario evaluar las restricciones de los requerimientos y establecer las asunciones que estamos haciendo.
