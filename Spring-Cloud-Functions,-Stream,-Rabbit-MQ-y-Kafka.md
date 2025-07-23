- [Spring Cloud Functions](#Spring-Cloud-Functions)
- [Spring Cloud Stream](#Spring-Cloud-Stream)
- [Rabbit MQ](#Rabbit-MQ)
- [Contenedores Docker con Rabbit MQ](#Contenedores-Docker-con-Rabbit-MQ)
- [Kafka Server](#Kafka-Server)
- [Contenedores Docker con Kafka](#Contenedores-Docker-con-Kafka)

# Spring Cloud Functions

Comenzamos creando el siguiente proyecto **message** en Spring Initializr con las siguientes características y agregando la dependencia de **Function Spring Cloud**:

<img width="1830" height="500" alt="proyecto message 1" src="https://github.com/user-attachments/assets/64ecbffa-bcb2-47de-93dc-1dcca2f4cedb" />

Luego de descomprimimos este proyecto y lo agregamos a los demas microservicios. Dentro de este creamos el paquete **dto** y en el el Record AccountsMsgDto:

<img width="1830" height="400" alt="proyecto message 2" src="https://github.com/user-attachments/assets/42d41a82-e6b5-4d42-a5f1-2fd114fcc36c" />

Creamos otro paquete llamado **functions** y en el la clase **MessageFunctions** con los siguientes Beans haciendo uso de las Functions que ofrece Java. En el primer Bean la entrada sera un objeto del tipo AccountsMsgDto al igual que su salida, mientras que en el segundo Bean la entrada sera AccountsMsgDto y la salida sera un Long:

<img width="1688" height="500" alt="proyecto message 3" src="https://github.com/user-attachments/assets/c8939746-e33e-432f-a14e-e65d525d5dbd" />

Estos Beans son para mostrar que los mensajes se han enviado correctamente.

En el archivo **pom.xml** agregaremos la dependencia de Spring cloud starter functions web que nos permitira que nuestros Beans sean expuestos como endpoints REST que se pueden consultar:

<img width="1403" height="500" alt="proyecto message 4" src="https://github.com/user-attachments/assets/c1c0593b-a37c-421b-9d50-c8c28b6f4636" />

Agregamos 2 breakpoints en los logs para que podamos ver los resultados:

<img width="1000" height="400" alt="proyecto message 5" src="https://github.com/user-attachments/assets/97c1b047-175c-4b0a-ad66-c99697938565" />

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

<img width="1230" height="500" alt="spring_cloud_stream 14" src="https://github.com/user-attachments/assets/6429776f-4664-445b-a26f-555f42e4379b" />

De igual manera, en el microservicio **Accounts** agregamos las dependencias para usar Spring Cloud Stream y conectarnos a Rabbit MQ:

<img width="1477" height="500" alt="spring_cloud_stream 15" src="https://github.com/user-attachments/assets/50e56eef-cf91-49c4-a240-a5be6092b9e2" />

En ese mismo microservicio, en el paquete **dto** creamos el siguiente Record:

<img width="1407" height="327" alt="spring_cloud_stream 16" src="https://github.com/user-attachments/assets/a6521457-e6c8-4842-b866-668db2877ee7" />

Configuramos el archivo **application.yml** para establecer el bind de salida al cual enviaremos el mensaje:

<img width="1538" height="547" alt="spring_cloud_stream 17" src="https://github.com/user-attachments/assets/b82b2e05-48c9-4470-b07a-881b88dbc155" />

Y las propiedades de conexión a Rabbit MQ:

<img width="1603" height="482" alt="spring_cloud_stream 18" src="https://github.com/user-attachments/assets/4d233869-cfb2-4a32-9789-6bd3e47272ae" />

Modificamos la clase AccountServiceImpl para poder primero log de los mensajes y segundo un Stream que nos ayudara a enviar los mensajes. Modificamos el código de la clase para crear una nueva Account para que se envíe al broker, incluso un método privado que hace eso:

<img width="1752" height="418" alt="spring_cloud_stream 20" src="https://github.com/user-attachments/assets/35dfac9b-a604-4876-97a9-4685733a08fb" />

<img width="1858" height="500" alt="spring_cloud_stream 21" src="https://github.com/user-attachments/assets/9bbcf0a7-17fc-4868-b3aa-1a7cde44e0b3" />

# Rabbit MQ

Vamos a la pagina de Rabbit MQ para poder descargar la imagen y ejecutarla desde nuestro Docker:

<img width="1507" height="500" alt="spring_cloud_stream 22" src="https://github.com/user-attachments/assets/cde1a493-0264-4204-99ee-cc20cd615fe3" />

El comando es:

`docker run -d -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:4-management`

Veremos que se crea la imagen:

<img width="1285" height="516" alt="spring_cloud_stream 23" src="https://github.com/user-attachments/assets/0f14d72d-a3aa-43ba-a8fa-3bf4d5965cab" />

<img width="1800" height="500" alt="spring_cloud_stream 24" src="https://github.com/user-attachments/assets/d85f493b-16a4-4858-9b79-bd8647874dd4" />

Iniciamos los microservicios en el orden que se ve la imagen (No se incluye LOANS ni CARDS por tema de simplicidad):

<img width="1800" height="533" alt="spring_cloud_stream 25" src="https://github.com/user-attachments/assets/61cd8ebb-9e23-4c2b-a891-686a2d0ca3f3" />

Previo a esto, iniciamos el servidor de Keycloak también en el contenedor.

Ingresamos a la consola administradora de Rabbit MQ con usuario y password **guest** respectivamente:

<img width="1236" height="308" alt="spring_cloud_stream 26" src="https://github.com/user-attachments/assets/5fa342c8-3f71-470f-a51d-657eec562220" />

Veremos los Exchanges creados por nuestros microservicios, al igual que los Queues y streams:

<img width="1363" height="500" alt="spring_cloud_stream 27" src="https://github.com/user-attachments/assets/a846cdc1-f47a-45d6-af79-89cadf15aa4a" />

<img width="1918" height="500" alt="spring_cloud_stream 28" src="https://github.com/user-attachments/assets/6745248f-fa15-44a1-9231-bf4996cf68ee" />

Luego de todo el proceso de obtener el Token y demás, enviamos la petición para crear una nueva Account:

<img width="1855" height="500" alt="spring_cloud_stream 29" src="https://github.com/user-attachments/assets/de631da7-5729-467c-9760-0be5b144487f" />

Veremos que en Rabbit MQ se ve que hubo movimiento con el mensaje enviado:

<img width="972" height="500" alt="spring_cloud_stream 30" src="https://github.com/user-attachments/assets/ed86f889-81e6-4594-ad65-87e7b3fd8bf1" />

Veremos la consola de logs de Accounts evidenciando que se envió el mensaje:

<img width="1847" height="902" alt="spring_cloud_stream 31" src="https://github.com/user-attachments/assets/e3574b1c-b549-4a43-8a45-bdaed39294f1" />

Y en la consola de Message que se recibió:

<img width="1777" height="182" alt="spring_cloud_stream 32" src="https://github.com/user-attachments/assets/79a0d116-589b-4ec2-a459-9cb5058f597c" />

Hacemos la configuración necesaria para enviar el mensaje de respuesta desde Message hacia Accounts. Algo importante es que en la tabla de Accounts se agrega un nuevo campo llamado **communication_SW** de tipo boolean que indica si se recibió el mensaje de respuesta. Se agrega también el binding de entrada y veremos en Rabbit MQ la siguiente configuración: 

<img width="1491" height="902" alt="spring_cloud_stream 33" src="https://github.com/user-attachments/assets/7cc00adb-1549-438b-b92c-e26364ab9072" />

<img width="1411" height="698" alt="spring_cloud_stream 34" src="https://github.com/user-attachments/assets/1b841e00-650d-4457-b238-b61e29fd0b85" />

Detenemos el servicio de Message y le ponemos break points. Lo iniciamos en modo Debug:

<img width="1918" height="852" alt="spring_cloud_stream 37" src="https://github.com/user-attachments/assets/413d2055-8054-4228-be04-83ced562ab15" />

Desde Postman enviamos de nuevo una petición para crear un Account y vemos que aun no se recibe el mensaje de respuesta dado los break points ya que en la tabla el campo boolean esta en FALSE:

<img width="1918" height="711" alt="spring_cloud_stream 35" src="https://github.com/user-attachments/assets/31ea2ba5-828f-4e70-b454-8e3abc5744c7" />

<img width="1722" height="520" alt="spring_cloud_stream 36" src="https://github.com/user-attachments/assets/85030cd7-881d-4c6e-8e87-d0e30da39f70" />

Ejecutamos step by step el servicio **Message** (botón similar a un Play-Pause cerca al botón de Stop) y veremos los mensajes en consola:

<img width="1918" height="486" alt="spring_cloud_stream 38" src="https://github.com/user-attachments/assets/3911e843-36c9-4a66-8374-3188e5b84970" />

<img width="1913" height="482" alt="spring_cloud_stream 39" src="https://github.com/user-attachments/assets/db3ef820-c7d8-4a67-8803-f9e09519ec3c" />

Si revisamos de nuevo la tabla, veremos que el campo boolean ahora es TRUE, confirmando que se recibió el mensaje y la comunicación fue exitosa en los 2 sentidos:

<img width="1756" height="528" alt="spring_cloud_stream 40" src="https://github.com/user-attachments/assets/9bf70e1a-4b27-41b6-b57f-ddbad34e6c3a" />

# Contenedores Docker con Rabbit MQ

Ahora procedemos a crear las imágenes de Docker incluyendo el broker de Rabbit MQ. Creamos las imágenes de los microservicios que tenemos hasta el momento y de Message con la versión S13 y las enviamos al Docker Hub:

<img width="1918" height="500" alt="Docker_rabbit_41" src="https://github.com/user-attachments/assets/cc54b54f-f98f-42f2-88d7-b09e0370a852" />

<img width="1292" height="392" alt="Docker_rabbit_42" src="https://github.com/user-attachments/assets/4fb43fc3-b5ca-483d-890f-438c9f45f8bc" />

Procedemos a modificar el archivo **docker-compose.yml** para agregar el servicio de Rabbit MQ:

<img width="1351" height="500" alt="Docker_rabbit_42a" src="https://github.com/user-attachments/assets/fcc16774-e1c2-4c65-805b-8eb511debe26" />

En el servicio de Accounts, agregamos la dependencia hacia el servicio de Rabbit MQ:

<img width="1852" height="500" alt="Docker_rabbit_42b" src="https://github.com/user-attachments/assets/8c1f7731-11f2-4bd6-9cf9-9295c7957786" />

Igualmente agregamos el servicio de Message:

<img width="1222" height="411" alt="Docker_rabbit_42c" src="https://github.com/user-attachments/assets/93666d13-44c2-4bd1-9d8d-f20b1593db3d" />

Procedemos a crear los contenedores de los servicios del archivo de docker compose:

<img width="1852" height="450" alt="Docker_rabbit_43" src="https://github.com/user-attachments/assets/4b9d815b-295a-454f-9171-2d24b2324f0a" />

<img width="1790" height="500" alt="Docker_rabbit_44" src="https://github.com/user-attachments/assets/344192f3-7804-4d66-9db0-9bc850a7edb4" />

Hacemos las pruebas hechas antes con previa configuración de nuevo de Keycloat en la nueva imagen creada y vemos los logs de Accounts y Message que evidencian el correcto funcionamiento de todo:

<img width="1918" height="500" alt="Docker_rabbit_45" src="https://github.com/user-attachments/assets/b2c4a637-61f3-4767-8d15-8862c60b71b3" />

<img width="1918" height="450" alt="Docker_rabbit_46" src="https://github.com/user-attachments/assets/3cbe231a-e2cc-4143-886d-466aa8b96b9f" />

# Kafka Server

Vamos a la pagina de Kafka y buscamos el comando para bajar la imagen:

<img width="1918" height="500" alt="kafka47" src="https://github.com/user-attachments/assets/9276ea2b-84c4-4580-b42b-4a0dae29e1b0" />

<img width="1033" height="500" alt="kafka 48" src="https://github.com/user-attachments/assets/5c25ab2c-78ea-4190-b17b-22a6397c00a6" />

Arrancamos el contenedor:

<img width="833" height="206" alt="kafka 49" src="https://github.com/user-attachments/assets/023db850-b3fb-40d2-8191-25452e741de3" />

<img width="1916" height="500" alt="kafka 50" src="https://github.com/user-attachments/assets/960e16d8-d610-4e5a-910d-18e199af52d5" />

Veremos que esta imagen ha arrancado con la ayuda de **kraft** que es el reemplazo de Zookeeper:

<img width="1918" height="500" alt="kafka 51" src="https://github.com/user-attachments/assets/507ef692-6887-433a-ae32-669561aa019e" />

En Intellij instalamos el plugin **kafkalytic** que nos permitira ver el estado de Kafka:

<img width="1602" height="500" alt="kafka 52" src="https://github.com/user-attachments/assets/6d53a063-bdb5-4ff7-b3db-0097f20f94a9" />

Tanto en Accounts como en Message quitamos la dependencia hacia Rabbit MQ y colocamos la de Kafka:

<img width="1416" height="382" alt="kafka 53" src="https://github.com/user-attachments/assets/7a10ccd2-2cc9-4061-ab14-34c5d4795433" />

<img width="1410" height="500" alt="kafka 54" src="https://github.com/user-attachments/assets/061a05a1-fbae-4a52-b304-e057d9917a59" />

De igual maneran en los arrchivos **application.yml** de ambos microservicios quitamos la propiedad de conexion hacia Rabbit MQ y colocamos la de Kafka aprovechando que hace parte de Spring Cloud Stream:

<img width="1918" height="500" alt="kafka 55" src="https://github.com/user-attachments/assets/bac21e42-f0fb-40af-8dc9-e27bd0fad180" />

Probamos en Intellij la conexion hacia Kafka y es exitosa:

<img width="1908" height="500" alt="kafka 56" src="https://github.com/user-attachments/assets/39d29a30-5d8a-44e9-89c5-dcf868de42d3" />

Veremos los consumers y los topics creados:

<img width="1908" height="500" alt="kafka 57" src="https://github.com/user-attachments/assets/8f6b48dd-48ec-4856-8a58-02817e99d5a5" />

Iniciamos el servicio de Message en modo Debug con un breakpoint en el log como lo hemos hecho antes:

<img width="1918" height="500" alt="kafka 59" src="https://github.com/user-attachments/assets/938e0d3a-a49a-439c-a4d5-0beebcbc9c08" />

Si hacemos de nuevo la prueba desde Postman para Accounts y vamos haciendo el debug en Message, veremos que el mensaje llega:

<img width="1918" height="411" alt="kafka 60" src="https://github.com/user-attachments/assets/d39b6832-681f-4cc1-9477-378a300e7b76" />

Y validamos en la base de datos que el campo booleano es True:

<img width="1918" height="500" alt="kafka 61" src="https://github.com/user-attachments/assets/53071fb3-1817-4852-bdba-e2492e623730" />

# Contenedores Docker con Kafka

Para este punto creamos de nuevo las imagenes pero con el tag S14 y las enviamos a Docker Hub. Modificamos de nuevo el archivo **docker-compose** en el cual removemos el servicio de Rabbit MQ y agregamos el de Kafka, al igual que actualizamos la dependencia de los servicios Accounts y Message hacia el broker, esta vez hacia kafka. Los cambios se pueden ver en el codigo en la version [V.9.1](https://github.com/nelsonortfan/MicroDockerSpringBoot/commit/eb2f9e702052f4e23f709a548b277095ab0ae419) y proceddemos a crear la imagen:

<img width="1812" height="436" alt="kafka docker 62" src="https://github.com/user-attachments/assets/77bf663f-3d1a-4021-af83-62c921667982" />

Procedemos hacer de nuevo todas las pruebas y vemos que son exitosas al revisar los Logs de los microservicios Accounts y Message:

<img width="1918" height="500" alt="kafka docker 63" src="https://github.com/user-attachments/assets/a4977cb7-a3fb-4770-9331-afb3b12a8b68" />

<img width="1582" height="500" alt="kafka docker 64" src="https://github.com/user-attachments/assets/07e4ca48-d0eb-47c0-a563-afdad4afec66" />

Procedemos a destruir los contenedores creados:

<img width="1862" height="551" alt="kafka docker 65" src="https://github.com/user-attachments/assets/4cd18712-78e1-46f8-9ec4-210845007a2f" />
