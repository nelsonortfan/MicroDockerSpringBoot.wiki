# Config Server


Este es un Servicio ofrecido por Spring Boot para centralizar las propiedades de una aplicación para que pueda ser tomada por varios contenedores al mismo tiempo. Para más información visitar el link [Spring Cloud Config Server](https://docs.spring.io/spring-cloud-config/docs/current/reference/html/)

Para acceder a estas propiedades, podemos usar 3 diferentes opciones que son:

- [Class Path Location Config Server](#Class-Path-Location-Config-Server)
- [File System Location](#File-System-Location)
- [Github Repository](#Github-Repository)

Para ello, tomamos el proyecto anterior y copiamos solo los microservicios sin el folder .idea y los copiamos en un nuevo folder llamado ConfigServer5. Desde la pagina de Spring creamos el proyecto base con las siguientes dependencias y lo descargamos. Lo descomprimimos y lo dejamos en el nuevo folder creado. Desde Intellij abrimos este folder y cargamos el proyecto con las dependencias de Maven:

![baseproyecto](https://github.com/user-attachments/assets/16a3e0d1-e5df-43e4-8337-1508be4d2a60)

Procedemos a realizar los cambios en las configuraciones. En nuestro caso, el Config Server se inicializara en el puerto 8071 por lo que hacemos las modificaciones correspondientes en el archivo application.yml.

En el proyecto de configserver, creamos un nuevo folder llamado **config** dentro de la carpeta resources y pegamos en el los archivos .yml del microservicio accounts pero lo renombramos. Una vez hecho esto, en los nuevos archivos copiados y renombrados solo dejaremos las propiedades **build** y **accounts**.

# Class Path Location Config Server

En el archivo application.yml del proyecto configserver configuramos lo siguiente para indicarle que tomara la configuración del Path:

![classpath0](https://github.com/user-attachments/assets/30b4737e-51d5-4d7e-b4db-f95a3d29cec7)

Inicializamos este servicio y vamos a la url **http://localhost:8071/accounts/default** donde veremos las propiedades cargadas gracias al actuator. Si queremos cambiamos default por prod o por qa para ver los otros profiles:

![classpath1](https://github.com/user-attachments/assets/ea7c6bdb-afd1-49d3-996b-65e473567806)




# File System Location


# Github Repository