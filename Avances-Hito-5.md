# Inspección de Código con Sonarqube 

Al inspeccionar nuestro codigo con la herramienta  Sonarqube evidenciamos vulneravilidades en nuestro codigo en los aspectos de mantenibilidad y fiabilidad, mientras que, en los aspectos de seguridad no se encontraron errores o vulnerabilidades.
![image](https://github.com/benjas909/IS-Grupo-16/assets/152534886/08a429cc-55d8-43bb-910d-3c2874f1218e)

**El primer quality issue que inspeccionamos fue el de mayor gravedad segun el la aplicacion Sonarqube, este es el siguiente:**
![image](https://github.com/benjas909/IS-Grupo-16/assets/152534886/be7e1b4e-2f72-48ec-9a13-e35106133a0d)

Este issue se presenta porque la variable 'var' puede ser accedida desde fuera de la funcion, comprometiendo asi el funcionamiento del resto del codigo y el mal uso de esta variable podria generar errores o bugs para nuestro software.

![image](https://github.com/benjas909/IS-Grupo-16/assets/152534886/949f20a8-f1d9-4d80-ab5b-f9ef7137f3c0)

Se corrigio utilizando el llamado 'let'para la variable tasa, remplazando remplazando asi el llamado 'var' a la constante.

**El segundo quality issue que identificamos fue uno de gravedad medio, que se repetia multiples veces dentro de nuestro desarrollo:**

![image](https://github.com/benjas909/IS-Grupo-16/assets/152534886/18552911-3aeb-4236-bdf1-c5478de25c0d)

Este issue se presenta porque existen comentarios o string sueltos dentro del codigo, la mayoria de estos no tienen utilidad, ya que se encuentran desactualizados, son redundantes o inutiles, por lo que es una buena practica eliminarlos para evitar futuras confusiones o problemas.

![image](https://github.com/benjas909/IS-Grupo-16/assets/152534886/b7fe6df0-7f4b-4905-affa-3129a19adef1)

se elimino el comentario redundante

De las recomendaciones hechas por la aplicacion Sonarqube valoramos las que tuvieron un impacto mayor en la mantenibilidad y fiabilidad del codigo, siendo estas las corregidas anteriormente, por lo que eliminamos muchos comentarios redundantes a lo largo del codigo y priorizamos el uso de llamados a variables coherentes dentro del desarrollo de nuestro software, por lo que remplazamos multiples llamados tipo 'var' o 'const' a llamados temporales tipo 'let' donde fuera necesario para mantener asi un codigo mas limpio u fiable.


# Mejoramiento de HU 

# Pruebas de Carga con Apache JMeter 

