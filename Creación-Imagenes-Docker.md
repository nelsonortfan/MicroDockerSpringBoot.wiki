# Creación Imágenes Docker


En este documento, veremos las diferentes maneras de crear una imagen Docker.

**1. Creación de Imágenes usando Dockerfile**

Para esta configuración, crearemos un archivo llamado _**Dockerfile**_ en la carpeta accounts el cual no deberá tener ninguna extensión.

* En este archivo definiremos la imagen base sobre la cual vamos a trabajar (Comando **FROM**), quien administrara esta imagen (Comando **LABEL**), pasaremos nuestro archivo jar a la imagen (Comando **COPY**) y el comando que usaremos para ejecutar el jar (Comando **ENTRYPOINT** separando cada palabra del comando por comillas).

* Para crear la imagen, desde la terminal usaremos el comando _**docker build**_ indicando la ruta (en este caso ya que esta en el mismo folder accounts usaremos el valor de "**.**") y el valor de **_-t_** para darle un etiquetado, en este el nombre **_Nelork/accounts_** y la versión sera S4 de sección 4:

Comando:

`docker build . -t Nelork/accounts:s4`

![Docker_normal_1](https://github.com/user-attachments/assets/def1178a-197d-4001-815a-5c0f5182b21e)

Es importante mencionar que Docker Desktop debe estar ejecutandose para que este comando funcione. Una vez termine, veremos en este software que la imagen fue creada:

![Docker_normal_2](https://github.com/user-attachments/assets/23ef65aa-6047-4557-b67a-c3a909e04f2f)

Con el comando docker images podemos ver las imágenes existentes y con el comando docker ps los contenedores que se estan ejecutando. Un contenedor es una instancia de una imagen:

![Docker_normal_3](https://github.com/user-attachments/assets/ea6e843e-b22e-4abe-8ed2-f37ca96d1308)

Para ejecutar un contenedor ejecutamos el comando:

`docker run -d -p 8081:8080 Nelork/accounts:s4`

donde

**-d** se usa para que no muestre la ejecución en tiempo real desde la ventana de comandos y en su lugar nos devuelva el id de la imagen.
**-p** se usa para hacer el Port Mapping. Dado que una imagen Docker trabaja aislada de la red, necesitamos exponer un puerto para que se pueda tener acceso a la aplicación, en este caso elegimos el puerto 8081. El puerto 8080 es el interno y es donde funciona nuestra App de Spring Boot.

![Docker_normal_4](https://github.com/user-attachments/assets/abe3b6f2-ea0d-4c44-94bf-357a947e3732)

Lo anterior también nos sirve para crear múltiples contenedores de la misma imagen en diferente puerto expuesto:

![Docker_normal_5](https://github.com/user-attachments/assets/6e857a3a-baed-4bff-b557-6f2bb8ae790a)

Veremos en Docker que se ejecutan múltiples contenedores:

![Docker_normal_7](https://github.com/user-attachments/assets/1b8ac655-d4d1-461c-952a-bb0ac2a4a2b7)

Podemos hacer una prueba desde Postman para ver que funcione nuestra App desde el contenedor:

![Docker_normal_6](https://github.com/user-attachments/assets/ab1324fd-05d9-4ec3-a2d1-8e4fcbcd9cae)

Detenemos nuestros contenedores desde Docker Desktop:

![Docker_normal_8](https://github.com/user-attachments/assets/d71697b0-10d2-44f2-b18c-ee57cd5393cb)

Si quieremos ver todos los contenedores, incluso si no estan ejecutandose, podemos usar `docker ps -a`:

![Docker_normal_9](https://github.com/user-attachments/assets/7498f38e-3051-4566-94ff-3dac7f1de69a)

**2. Creación de Imágenes Docker usando DockerBuild**

En esta opción, trabajaremos directamente con la ayuda de Maven. Se basa en el uso de **buildpacks** incluidos en el **plugin**de Spring Boot en Maven. Lo que tenemos que hacer es modificar el archivo **pom.xml** agregando la etiqueta `<packaging>` indicando que nuestro artefacto a generar es un **jar** y posteriormente en el plugin de Spring Boot en la etiqueta `<configuration>` agregamos la etiqueta `<image>` y dentro de ella `<name>` que indicara el nombre de la imagen. Algo a tener en cuenta es que ese nombre que le daremos debe cumplir ciertos patrones como por ejemplo que no debe ir en mayúsculas o caracteres extraños. En el nombre podemos usar como variable el nombre del artifact que creamos con Maven:

Una vez hecho este cambio, ejecutamos el comando:

`mvn spring-boot:build-image` 

y se procederá a hacer la construcción:

![Docker_build1](https://github.com/user-attachments/assets/329e96bd-c6cf-4254-a8be-addf264132ed)

Veremos que en Docker se construirá la imagen pero tambien tendra las imagenes de los buildpacks como soporte:

![Docker_build2](https://github.com/user-attachments/assets/f490f10a-1072-410d-9880-390fd31dd66f)

Podemos usar los comandos del punto anterior para ver las imágenes y proceder a crear nuestro contenedor con la imagen que nos interesa:

![Docker_build3](https://github.com/user-attachments/assets/2521c78e-aa9d-4857-abf4-df75a431477c)

Veremos en Docker que nuestro contenedor se ejecuta:

![Docker_build5](https://github.com/user-attachments/assets/9c4d2879-a045-4dc2-bb92-6c61551eefa5)

De nuevo hacemos una prueba desde Postman y todo funciona como se espera:

![Docker_build4](https://github.com/user-attachments/assets/4d8e512d-fcc3-4586-b775-d837011af229)


