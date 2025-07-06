- [Keycloak Server](#Keycloak-Server)
- [Client Credentials](#Client-Credentials)
- [Arquitectura Gateway Server](#Arquitectura-Gateway-Server)
- [Modificación de rutas](#Modificación-de-rutas)
- [Contenerización de los servicios](#Contenerización-de-los-servicios)

# Keycloak Server

Comenzamos haciendo la instalacion de Keycloak, en este caso usaremos una imagen de Docker para lo cual ejecutamos el siguiente comando:

`docker run -d -p 7080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.2.5 start-dev`

Veremos que se crea correctamente:

![Docker keycloak Inicio](https://github.com/user-attachments/assets/6b32722d-417b-4aaa-9574-852e030b9a53)

Una vez iniciado, abrimos la consola en el puerto 7080 ya que el 8080 esta siendo usado por el microservicios ACCOUNTS. 

# Client Credentials

Empezaremos creando un cliente que use la opción Client Credentials. Con esta opción, el Gatewayserver se encarga de todo y no es necesario que el usuario final tenga que loguear en Keycloak para ser validado. Vamos a Keycloak y creamos un cliente con el nombre eazybank-callcenter-cc con la descripción y diciendo que es un cliente tipo OpenID Connect. Damos click en Next:

![Cliente 0](https://github.com/user-attachments/assets/5696dea3-79cb-46dc-963d-1794bf2fedb2)


