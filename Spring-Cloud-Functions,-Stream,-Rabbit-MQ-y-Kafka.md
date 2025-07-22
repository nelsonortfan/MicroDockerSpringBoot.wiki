- [Spring Cloud Functions](#Spring-Cloud-Functions)
- [Client Credentials](#Client-Credentials)
- [Configuración Gatewayserver](#Configuración-Gatewayserver)
- [Autenticación por Roles](#Autenticación-por-Roles)
- [Registrar Cliente y Usuario Final](#Registrar-Cliente-y-Usuario-Final)
- [Docker Compose](#Docker-Compose)

# Spring Cloud Functions

Comenzamos creando el siguiente proyecto **message** en Spring Initializr con las siguientes características y agregando la dependencia de **Function Spring Cloud**:

<img width="1830" height="868" alt="proyecto message 1" src="https://github.com/user-attachments/assets/64ecbffa-bcb2-47de-93dc-1dcca2f4cedb" />

Luego de descomprimimos este proyecto y lo agregamos a los demas microservicios. Dentro de este creamos el paquete **dto** y en el el Record AccountsMsgDto:

<img width="1842" height="507" alt="proyecto message 2" src="https://github.com/user-attachments/assets/42d41a82-e6b5-4d42-a5f1-2fd114fcc36c" />

Creamos otro paquete llamado **functions** y en el la clase **MessageFunctions** con los siguientes Beans haciendo uso de las Functions que ofrece Java. En el primer Bean la entrada sera un objeto del tipo AccountsMsgDto al igual que su salida, mientras que en el segundo Bean la entrada sera AccountsMsgDto y la salida sera un Long:

<img width="1688" height="837" alt="proyecto message 3" src="https://github.com/user-attachments/assets/c8939746-e33e-432f-a14e-e65d525d5dbd" />

Estos Beans son para mostrar que los mensajes se han enviado correctamente.

En el archivo **pom.xml** agregaremos la dependencia de Spring cloud starter functions web que nos permitira que nuestros Beans sean expuestos como endpoints REST que se pueden consultar:

<img width="1403" height="652" alt="proyecto message 4" src="https://github.com/user-attachments/assets/c1c0593b-a37c-421b-9d50-c8c28b6f4636" />

