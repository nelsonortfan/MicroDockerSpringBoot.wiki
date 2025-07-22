- [Spring Cloud Functions](#Spring-Cloud-Functions)
- [Spring Cloud Stream](#Spring-Cloud-Stream)
- [Configuración Gatewayserver](#Configuración-Gatewayserver)
- [Autenticación por Roles](#Autenticación-por-Roles)
- [Registrar Cliente y Usuario Final](#Registrar-Cliente-y-Usuario-Final)
- [Docker Compose](#Docker-Compose)

# Spring Cloud Functions

Comenzamos creando el siguiente proyecto **message** en Spring Initializr con las siguientes características y agregando la dependencia de **Function Spring Cloud**:

<img width="1830" height="500" alt="proyecto message 1" src="https://github.com/user-attachments/assets/64ecbffa-bcb2-47de-93dc-1dcca2f4cedb" />

Luego de descomprimimos este proyecto y lo agregamos a los demas microservicios. Dentro de este creamos el paquete **dto** y en el el Record AccountsMsgDto:

<img width="1842" height="500" alt="proyecto message 2" src="https://github.com/user-attachments/assets/42d41a82-e6b5-4d42-a5f1-2fd114fcc36c" />

Creamos otro paquete llamado **functions** y en el la clase **MessageFunctions** con los siguientes Beans haciendo uso de las Functions que ofrece Java. En el primer Bean la entrada sera un objeto del tipo AccountsMsgDto al igual que su salida, mientras que en el segundo Bean la entrada sera AccountsMsgDto y la salida sera un Long:

<img width="1688" height="500" alt="proyecto message 3" src="https://github.com/user-attachments/assets/c8939746-e33e-432f-a14e-e65d525d5dbd" />

Estos Beans son para mostrar que los mensajes se han enviado correctamente.

En el archivo **pom.xml** agregaremos la dependencia de Spring cloud starter functions web que nos permitira que nuestros Beans sean expuestos como endpoints REST que se pueden consultar:

<img width="1403" height="500" alt="proyecto message 4" src="https://github.com/user-attachments/assets/c1c0593b-a37c-421b-9d50-c8c28b6f4636" />

Agregamos 2 breakpoints en los logs para que podamos ver los resultados:

<img width="1050" height="500" alt="proyecto message 5" src="https://github.com/user-attachments/assets/97c1b047-175c-4b0a-ad66-c99697938565" />

Luego abrimos la Collection de Postman y hacemos las peticiones REST cuyos endpoints son iguales a los nombres de los Beans:

<img width="1352" height="500" alt="proyecto message 6" src="https://github.com/user-attachments/assets/31866802-0030-4b90-9713-902bbd801e12" />

<img width="1845" height="500" alt="proyecto message 7" src="https://github.com/user-attachments/assets/b1474184-5d85-492f-bd1b-17cf3872646b" />

Si intentamos enviar la tercera petición de la Collection fallara ya que no esta configurado para que los 2 Beans funcionen como una sola lógica:

<img width="1852" height="500" alt="proyecto message 8" src="https://github.com/user-attachments/assets/90305299-8db4-4531-bdb4-bc3d5badeb4b" />

Para arreglarlo, vamos al archivo **application.yml** y definimos el endpoint bajo la propiedad **spring.cloud.function.definition**, también cambiamos el puerto de inicio para que no entre en conflicto con el microservicio Accounts:

<img width="1047" height="300" alt="proyecto message 9" src="https://github.com/user-attachments/assets/5c0e5ddd-1098-40ba-9376-fb0cfd2f4dc8" />

Iniciamos de nuevo el microservicio y esta vez funcionara sin inconveniente:

<img width="1847" height="500" alt="proyecto message 10" src="https://github.com/user-attachments/assets/95a4960e-77f3-4fcd-8bed-513f783e7626" />

Vemos también los Logs en consola y se visualizan los mensajes:

<img width="1782" height="300" alt="proyecto message 11" src="https://github.com/user-attachments/assets/b083ca5b-c1e1-4bde-bef7-36fad7f9af2f" />
 

# Spring Cloud Stream

A continuación usaremos la librería Spring Cloud Stream, la cual nos permitirá conectarnos a Brokers como Rabbit MQ o Kafka de manera sencilla y sin tanta configuración. Adicional, internamente trabaja con Spring Cloud Function, razón por la cual retiramos las anteriores librerías del archivo **pom.xml**. También agregamos la dependencia que nos permitirá conectarnos a Rabbit MQ:

<img width="1482" height="500" alt="spring_cloud_stream 12" src="https://github.com/user-attachments/assets/1a2299b8-df43-4b87-b831-1ce925b9ce64" />

De igual manera añadimos el plugin para poder crear después la imagen de Docker:

<img width="1471" height="500" alt="spring_cloud_stream 13" src="https://github.com/user-attachments/assets/4ee8dffc-0d3d-4b12-824c-d75e0be14480" />

Luego, en el archivo **application.yml** bajo la propiedad de spring.cloud.stream agregaremos los bindings y le daremos nombres para poder identificar cuales serán de entrada y cuales de salida para enviar los mensajes al broker, al igual que los parámetros de conexión hacia el broker de Rabbit MQ:

<img width="1230" height="702" alt="spring_cloud_stream 14" src="https://github.com/user-attachments/assets/6429776f-4664-445b-a26f-555f42e4379b" />




