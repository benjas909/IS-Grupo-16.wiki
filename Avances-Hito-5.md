# Inspección de Código con Sonarqube 

Al inspeccionar nuestro código con la herramienta  Sonarqube evidenciamos vulnerabilidades en nuestro código en los aspectos de mantenibilidad y fiabilidad, mientras que, en los aspectos de seguridad no se encontraron errores o vulnerabilidades.
![image](https://github.com/benjas909/IS-Grupo-16/assets/152534886/08a429cc-55d8-43bb-910d-3c2874f1218e)

**El primer quality issue que inspeccionamos fue el de mayor gravedad según el la aplicación Sonarqube, este es el siguiente:**

![image](https://github.com/benjas909/IS-Grupo-16/assets/152534886/be7e1b4e-2f72-48ec-9a13-e35106133a0d)

La quality afectada es Mantainability, porque en javascript ahora se aconseja el uso de const o let en vez de var, lo que permite mejor mantenibilidad del software a futuro, escribiendo código estandarizado.

![image](https://github.com/benjas909/IS-Grupo-16/assets/152534886/949f20a8-f1d9-4d80-ab5b-f9ef7137f3c0)

Se corrigió utilizando el llamado 'let' para la variable tasa, remplazando remplazando asi el llamado 'var' a la constante.

**El segundo quality issue que identificamos fue uno de gravedad medio, que se repetia multiples veces dentro de nuestro desarrollo:**

![image](https://github.com/benjas909/IS-Grupo-16/assets/152534886/18552911-3aeb-4236-bdf1-c5478de25c0d)

Este issue se presenta porque existen comentarios o string sueltos dentro del código, la mayoría de estos no tienen utilidad, ya que se encuentran desactualizados, son redundantes o inútiles, por lo que es una buena practica eliminarlos para evitar futuras confusiones o problemas.

![image](https://github.com/benjas909/IS-Grupo-16/assets/152534886/b7fe6df0-7f4b-4905-affa-3129a19adef1)

se elimino el comentario redundante

De las recomendaciones hechas por la aplicación Sonarqube valoramos las que tuvieron un impacto mayor en la mantenibilidad y fiabilidad del código, siendo estas las corregidas anteriormente, por lo que eliminamos muchos comentarios redundantes a lo largo del cídigo y priorizamos el uso de llamados a variables coherentes dentro del desarrollo de nuestro software, por lo que remplazamos múltiples llamados tipo 'var' o 'const' a llamados temporales tipo 'let' donde fuera necesario para mantener así un código mas limpio y fiable.


# Mejoramiento de HU 

En relación a las HU implementadas en las entregar anteriores, al hacer el análisis con Sonarqube, la única quality issue que tenía un impacto significativo fue la primera mencionada en la sección anterior y fue corregida.

El otro quality issue descrito, así como la mayoría de los observados al utilizar la herramienta, no están relacionados a nuestras HUs y no presentan un problema de mayor gravedad, por lo que no se justifican cambios urgentes en el código, más allá de eliminar comentarios o strings sueltos como en la quality issue corregida.

La nueva versión del código ya fue actualizada en los archivos del repositorio y queda versionado en la carpeta "inspections/".

# Pruebas de Carga con Apache JMeter 

Se han creado 3 pruebas de carga:
-Test Create User
-Test Get Clients
-Test Login

La prueba de carga que se ejecutó fue la de Test Login
Se hicieron 2 tests con distintos parametros. 
El primer test no logró superar 1 segundo de tiempo de respuesta, , los parametros usados fueron: 40 threads, 5 segundos de subida, 10 bucles.
El segundo test pasó el segundo de tiempo de respuesta, los parametros usados fueron: 90 threads, 5 segundos de subida, 5 bucles.

Creemos que se alcanza el resultado esperado, ya que se logra demorar menos de 1 segundo por respuesta con 400 login de usuario en un corto lapso de tiempo. Esto testeado en un pc relativamente malo. 

Si se necesitaría mayor poder de procesamiento habría que hostear el backend en un mejor pc.
