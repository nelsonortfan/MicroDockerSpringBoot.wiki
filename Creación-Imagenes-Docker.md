# Creación Imágenes Docker


En este documento, veremos las diferentes maneras de crear una imagen Docker.

**1. Creación de Imágenes usando Dockerfile**

Para esta configuración, crearemos un archivo llamado _**Dockerfile**_ en la carpeta accounts el cual no deberá tener ninguna extensión.

* En este archivo definiremos la imagen base sobre la cual vamos a trabajar (Comando **FROM**), quien administrara esta imagen (Comando **LABEL**), pasaremos nuestro archivo jar a la imagen (Comando **COPY**) y el comando que usaremos para ejecutar el jar (Comando **ENTRYPOINT** separando cada palabra del comando por comillas).

* Para crear la imagen, desde la terminal usaremos el comando _**docker build**_ indicando la ruta (en este caso ya que esta en el mismo folder accounts usaremos el valor de "**.**") y el valor de **_-t_** para darle un etiquetado, en este el nombre **_Nelork/accounts_** y la versión sera S4 de sección 4:

Comando:

`docker build . -t Nelork/accounts:s4`

![Docker_normal_1](https://github.com/user-attachments/assets/def1178a-197d-4001-815a-5c0f5182b21e)
