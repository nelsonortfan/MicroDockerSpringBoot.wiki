- [Keycloak Server](#Keycloak-Server)
- [Client Credentials](#Client-Credentials)
- [Configuración Gatewayserver](#Configuración-Gatewayserver)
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

En la opcion de Realm settings del Realm Master, podemos ver la url de los endpoints que usaremos desde nuestro microservicio Gateway para comunicarnos:

![endpoint 5](https://github.com/user-attachments/assets/e44483c4-84aa-4169-be92-8a3059e6b724)

![endpoint 6](https://github.com/user-attachments/assets/51a9cbe6-eab2-4933-bc7a-1c7f98a83d50)

Si damos click veremos todas las urls necesarias:

![endpoint 7](https://github.com/user-attachments/assets/d2ba5be9-dd06-406a-894e-6c193194c2e5)

Desde Postman haremos una petición POST hacia el endpoint token_endpoint con la siguiente configuración agregando el cliente ID y el secreto que vimos anteriormente. Incluimos también el Scope para que traiga un token adicional con mas información:

![endpoint 8](https://github.com/user-attachments/assets/84fadf87-fc82-4b7f-a8b3-6c860c3218f7)

Esta sera la respuesta:

![endpoint 9](https://github.com/user-attachments/assets/38edc7b3-2512-4f5d-bd5f-336cc8a20472)

![endpoint 10](https://github.com/user-attachments/assets/6ca7fecc-bab4-4636-8157-471d762b5fbd)

Si quitamos en la petición en el scope la opcion openId, veremos esta respuesta:

![endpoint 11](https://github.com/user-attachments/assets/2894681f-8c14-4d04-af7d-10e0507d7de4)

![endpoint 12](https://github.com/user-attachments/assets/5262181d-6820-45b6-913f-861f618b9b90)

# Configuración Gatewayserver


