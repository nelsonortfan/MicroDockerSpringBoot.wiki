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

En el servicio accounts, borramos los archivos .yml relacionados a los profiles prod y qa mientras que en el archivo default quitamos las propiedades config, profile, build y accounts.

En la propiedad de spring del mismo archivo .yml de accounts, le damos un mismo nombre y debe ser el mismo con el que nombramos los archivos .yml copiados en el configserver para que los pueda identificar:

![classpath2](https://github.com/user-attachments/assets/68dfacd5-8cbd-49c7-940c-5b27dd1c81b1)

Nos devolvemos a la pagina de Spring Boot y agregamos la dependencia de Config client:

![classpath3](https://github.com/user-attachments/assets/9dba173e-75e9-442a-9466-d073f6758d79)

Le damos click en la opción de **Explore** y copiamos la versión de **spring cloud version** y también la nueva dependencia agregada. Esto ira en el archivo **pom.xml** del servicio accounts. Tambien buscar la parte del **dependency Management** y copiarla:

![classpath4](https://github.com/user-attachments/assets/f770237a-8d36-4e97-a634-6022bb306c7a)

Nuestro archivo debe tener las siguientes modificaciones, hacemos un recargue de dependencias con la ayuda de Maven:

![classpath5](https://github.com/user-attachments/assets/bbc5b6f2-df5d-4112-8da2-00e956a9cfb1)

![classpath6](https://github.com/user-attachments/assets/4c034813-72a3-417a-98bc-f742a9a1da7a)

Abrimos el archivo application.yml de accounts y agregamos el profile de prod y adicional el config donde le indicaremos que usaremos el configserver para tomar estas propiedades:

![classpath7](https://github.com/user-attachments/assets/c451154b-061d-4c23-888e-3e27e4fbbec4)

En este caso el parámetro **optional** se usa para indicar de que en caso de no encontrar el servicio de configserver funcionando entonces el servicio accounts pueda iniciar sin problema.

Arrancamos primero el servicio de configserver y luego el de accounts:

![classpath7_5](https://github.com/user-attachments/assets/687cacd1-22c2-4bea-8864-a6274bd4da21)

Posteriormente vemos las propiedades del profile prod gracias a la ayuda del actuator:

![classpath8](https://github.com/user-attachments/assets/b403ec9e-ed88-4b2f-9672-212e0881e42f)

Finalmente, hacemos la prueba de uno de los servicios desde Postman y vemos que las propiedades han cargado sin inconveniente:

![classpath9](https://github.com/user-attachments/assets/507ef174-c117-441a-abb5-7b3e18362d7e)

# File System Location


# Github Repository