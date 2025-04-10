# Creación Imágenes Docker


En este documento, veremos las diferentes maneras de crear una imagen Docker.

- [Creación de Imágenes usando Dockerfile](#Creación-de-Imágenes-usando-Dockerfile)
- [Creación de Imágenes Docker usando DockerBuild](#Creación-de-Imágenes-Docker-usando-DockerBuild)
- [Uso de Google JIB](#Uso-de-Google-JIB)
- [Despliegue de Imágenes en DockerHub](#Despliegue-de-Imágenes-en-DockerHub)
- [Uso Docker Compose](#Uso-Docker-Compose)

## Creación de Imágenes usando Dockerfile

Para esta configuración, crearemos un archivo llamado _**Dockerfile**_ en la carpeta accounts el cual no deberá tener ninguna extensión.

* En este archivo definiremos la imagen base sobre la cual vamos a trabajar (Comando **FROM**), quien administrara esta imagen (Comando **LABEL**), pasaremos nuestro archivo jar a la imagen (Comando **COPY**) y el comando que usaremos para ejecutar el jar (Comando **ENTRYPOINT** separando cada palabra del comando por comillas).

* Para crear la imagen, desde la terminal usaremos el comando _**docker build**_ indicando la ruta (en este caso ya que esta en el mismo folder accounts usaremos el valor de "**.**") y el valor de **_-t_** para darle un etiquetado, en este el nombre **_Nelork/accounts_** y la versión sera S4 de sección 4:

Comando:

`docker build . -t Nelork/accounts:s4`

![Docker_normal_1](https://github.com/user-attachments/assets/def1178a-197d-4001-815a-5c0f5182b21e)

Es importante mencionar que Docker Desktop debe estar ejecutándose para que este comando funcione. Una vez termine, veremos en este software que la imagen fue creada:

![Docker_normal_2](https://github.com/user-attachments/assets/23ef65aa-6047-4557-b67a-c3a909e04f2f)

Con el comando docker images podemos ver las imágenes existentes y con el comando docker ps los contenedores que se están ejecutando. Un contenedor es una instancia de una imagen:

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

Si queremos ver todos los contenedores, incluso si no están ejecutándose, podemos usar `docker ps -a`:

![Docker_normal_9](https://github.com/user-attachments/assets/7498f38e-3051-4566-94ff-3dac7f1de69a)

## Creación de Imágenes Docker usando DockerBuild

En esta opción, trabajaremos directamente con la ayuda de Maven. Se basa en el uso de **buildpacks** incluidos en el **plugin**de Spring Boot en Maven. Lo que tenemos que hacer es modificar el archivo **pom.xml** agregando la etiqueta `<packaging>` indicando que nuestro artefacto a generar es un **jar** y posteriormente en el plugin de Spring Boot en la etiqueta `<configuration>` agregamos la etiqueta `<image>` y dentro de ella `<name>` que indicara el nombre de la imagen. Algo a tener en cuenta es que ese nombre que le daremos debe cumplir ciertos patrones como por ejemplo que no debe ir en mayúsculas o caracteres extraños. En el nombre podemos usar como variable el nombre del artifact que creamos con Maven:

Una vez hecho este cambio, ejecutamos el comando:

`mvn spring-boot:build-image` 

y se procederá a hacer la construcción:

![Docker_build1](https://github.com/user-attachments/assets/329e96bd-c6cf-4254-a8be-addf264132ed)

Veremos que en Docker se construirá la imagen pero también tendrá las imágenes de los buildpacks como soporte:

![Docker_build2](https://github.com/user-attachments/assets/f490f10a-1072-410d-9880-390fd31dd66f)

Podemos usar los comandos del punto anterior para ver las imágenes y proceder a crear nuestro contenedor con la imagen que nos interesa:

![Docker_build3](https://github.com/user-attachments/assets/2521c78e-aa9d-4857-abf4-df75a431477c)

Veremos en Docker que nuestro contenedor se ejecuta:

![Docker_build5](https://github.com/user-attachments/assets/9c4d2879-a045-4dc2-bb92-6c61551eefa5)

De nuevo hacemos una prueba desde Postman y todo funciona como se espera:

![Docker_build4](https://github.com/user-attachments/assets/4d8e512d-fcc3-4586-b775-d837011af229)

## Uso de Google JIB

Con esta opción, Google brinda un plugin de Maven para crear una imagen de Java, la cual no requiere tener instalado localmente Docker en nuestro PC, ya que la imagen se puede crear directamente sobre un repositorio. En nuestro caso lo dejaremos en el Docker local por simplicidad.

Lo primero a realizar en esta opción es configurar en el archivo **pom.xml** el tema `<packaging> `con el valor **jar** para nuestra aplicación de Spring Boot. Luego en la opcion de `<build>` y dentro de los `<plugins>` agregamos el siguiente plugin que contiene la información de   donde se incluye el nombre de la imagen que le vamos a dar:

![dockerjib1](https://github.com/user-attachments/assets/40d77a1a-5af2-48ba-98eb-6a3f8988954a)

En caso de que no se reconozca, se debe sincronizar Maven para que descargue el plugin.

Una vez detectado el plugin, ejecutamos el siguiente comando de Maven para construir la imagen:

mvn compile jib:dockerBuild

y veremos que se construye la imagen:

![dockerjib2](https://github.com/user-attachments/assets/61411356-bfe5-4760-8b73-854ab71298b6)

Veremos que finaliza exitosamente:

![dockerjib3](https://github.com/user-attachments/assets/cc408295-2563-4c2d-a681-95912b42c35b)

Veremos que en Docker Desktop se crea la imagen:

![dockerjib4](https://github.com/user-attachments/assets/c14b8cf9-eb1c-4154-b939-13209e16cb5e)

Creamos el contenedor y lo vemos ejecutandose en Docker Desktop:

![dockerjib5](https://github.com/user-attachments/assets/660cd428-402e-4d63-8f0a-83353304dfea)

Y finalmente hacemos pruebas con Postman donde vemos que funciona correctamente:

![dockerjib6](https://github.com/user-attachments/assets/9019dd28-175c-476a-981a-d8252d836fa4)

## Despliegue de Imágenes en DockerHub

Para desplegar las imagenes locales en DockerHub ejecutamos el siguiente comando:

`docker image push docker.io/nelork/accounts:s4`

![dockerHub2](https://github.com/user-attachments/assets/142cce7f-b98b-4f30-81d0-10feac176ab8)

En el Docker Desktop, veremos que en la pestaña de Hub Repositories se tiene la imagen que ya se subio:

![dockerHub3](https://github.com/user-attachments/assets/01e0fd03-80b7-4a3e-aebd-f35ad37f4af9)

Si visitamos Docker Hub, vemos que la imagen se ha subido:

![dockerHub4](https://github.com/user-attachments/assets/b117dbec-daf4-4505-b7d0-28cad6f930bb)

Ahora localmente podremos eliminar nuestra imagen y si la queremos volver a descargar del DockerHub, ejecutamos el siguiente comando:

`docker pull nelork/accounts:s4`

![dockerHub5](https://github.com/user-attachments/assets/d666585b-0232-429c-a767-ca5865a3350f)

Y de esa manera tendremos la imagen localmente para trabajar.

## Uso Docker Compose

Se puede repetir el mismo proceso con los otros microservicios y localmente tendremos las 3 imágenes de nuestro sistema:

![docker-compose0](https://github.com/user-attachments/assets/81e840da-4fcb-4a21-bf33-438ebee38694)

Procedemos entonces a crear el archivo **docker-compose.yml** en el cual ingresaremos los 3 servicios con su descripción e indicando que se tomara la imagen de manera local (Docker Desktop instalado en el PC). Crearemos también una red (Network eazybytes) para que los microservicios puedan comunicarse entre si y adicional le daremos nombres a los contenedores para que no genere nombres aleatorios:


![docker-compose1](https://github.com/user-attachments/assets/116545e1-4366-434e-b704-6640cf550e2d)
![docker-compose2](https://github.com/user-attachments/assets/04381590-085e-4c32-9379-0e09686e871e)
![docker-compose3](https://github.com/user-attachments/assets/0486a2f5-22d1-4474-acf5-4a8d6dbc0f53)

Posteriormente ejecutamos el siguiente comando para subir las 3 imágenes con ayuda del Docker Compose:

`docker compose up -d`

donde el termino **-d** evita que nos salga información en la consola:

![docker-compose4](https://github.com/user-attachments/assets/41c4210b-7169-4a1e-be2a-316fea2f72c6)

Veremos que automáticamente se crean los contenedores:

![docker-compose5](https://github.com/user-attachments/assets/eb0699b2-edad-4813-ab88-4ca43af2fc27)

En Docker Desktop podemos instalar plugins y extensiones, en este caso instalaremos una para ver los logs:

![docker-compose6](https://github.com/user-attachments/assets/e23ef61c-b631-454e-8dd5-292b9af215d8)

Con ella podremos ver los logs de los contenedores ejecutándose y podemos filtrarlo por el que queramos:

![docker-compose7](https://github.com/user-attachments/assets/8212201e-63f9-44c6-9ac9-6f416d30e596)

Por medio del siguiente comando podemos detener los 3 contenedores al mismo tiempo:

`docker compose stop`

![docker-compose8](https://github.com/user-attachments/assets/daa7b8aa-7574-4a8d-8d55-b034b05d892e)

Veremos que los contenedores se apagan:
 
![docker-compose9](https://github.com/user-attachments/assets/893c5897-ab7a-4111-bdc1-b4bba4dfe52c)

En caso de que no los queramos apagar sino eliminar, usamos el siguiente comando:

`docker compose down`

![docker-compose10](https://github.com/user-attachments/assets/b8f2d925-4333-4a02-8af2-d876e8f604a6)
