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

Empezaremos creando un cliente que use la opción Client Credentials. Con esta opción, el Gatewayserver se encarga de todo y no es necesario que el usuario final tenga que loguear en Keycloak para ser validado. Vamos a Keycloak y creamos un cliente con el nombre **eazybank-callcenter-cc** con la descripción y diciendo que es un cliente tipo OpenID Connect. Damos click en Next:

![Cliente 0](https://github.com/user-attachments/assets/5696dea3-79cb-46dc-963d-1794bf2fedb2)

Autorizamos la autenticación del cliente y dejamos que el flujo sea basado por cuentas de servicio de Roles:

![cliente 1](https://github.com/user-attachments/assets/9512d859-ac43-4ffc-b34a-c34923a5cc0c)

Dejamos vacías las urls siguientes y damos click en Save:

![cliente 2](https://github.com/user-attachments/assets/a3b8e7cd-4ecf-423a-8d25-6bacdb3e10b2)

Veremos que el cliente fue creado satisfactoriamente:

![cliente 3](https://github.com/user-attachments/assets/d326c23e-4339-40a2-a898-eb56a4a8eff3)

Si damos click en la pestaña de Credenciales veremos el secret del cliente el cual usaremos posteriormente para solicitar el token:

![cliente 4](https://github.com/user-attachments/assets/68f41a6d-1ce9-4dad-9e7d-cc672302c64f)



