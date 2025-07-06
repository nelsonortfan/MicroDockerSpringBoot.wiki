- [Keycloak Server](#Keycloak-Server)
- [Client Credentials](#Client-Credentials)
- [Configuración Gatewayserver](#Configuración-Gatewayserver)
- [Autenticación por Roles](#Autenticación-por-Roles)
- [Registrar Cliente y Usuario Final](#Registrar-Cliente-y-Usuario-Final)
- [Docker Compose](#Docker-Compose)

# Keycloak Server

Comenzamos haciendo la instalacion de Keycloak, en este caso usaremos una imagen de Docker para lo cual ejecutamos el siguiente comando:

`docker run -d -p 7080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.2.5 start-dev`

Veremos que se crea correctamente:

![Docker keycloak Inicio](https://github.com/user-attachments/assets/6b32722d-417b-4aaa-9574-852e030b9a53)

Una vez iniciado, abrimos la consola en el puerto 7080 ya que el 8080 esta siendo usado por el microservicios ACCOUNTS. 

# Client Credentials

Usada para conectar APIs entre si. Es la más simple y se usa **solo si no existen UI o usuarios finales** en el proceso:

![imagen](https://github.com/user-attachments/assets/bbc5a05f-fe1d-4741-98c2-050ba9f52b37)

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

Si quitamos en la petición en el scope la opción openId, veremos esta respuesta:

![endpoint 11](https://github.com/user-attachments/assets/2894681f-8c14-4d04-af7d-10e0507d7de4)

![endpoint 12](https://github.com/user-attachments/assets/5262181d-6820-45b6-913f-861f618b9b90)

# Configuración Gatewayserver

En el proyecto de Gateway Server, se agregan las siguientes dependencias en el archivo pom.xml para que se pueda trabajar con Keycloak:

![Gateway 13](https://github.com/user-attachments/assets/4c3f0e74-0510-409d-b4ba-c6b295a041c3)

Modificamos la aplicación creando una clase que nos permita acceder a las peticiones POST estando autenticado mientras que los GET no tienen restricción:

![Gateway 14](https://github.com/user-attachments/assets/1f9204c6-c9b5-4000-982a-1fccf4d59e51)

En el archivo de properties, copiamos la url de Keycloak para poderse conectar y validar:

![Gateway 15](https://github.com/user-attachments/assets/5aad87e4-489b-48dd-b28e-9e997a73b0da)

Iniciamos todos los servicios, dejando de ultimas el Gateway:

![Gateway 16](https://github.com/user-attachments/assets/0bb1638f-ea84-4b67-a3eb-cbd17c79c8f9)

Vemos que las peticiones GET no requieren autenticación:

![Gateway 17](https://github.com/user-attachments/assets/6fb3d282-ff88-40b0-8356-002066178057)

Si hacemos una peticion POST fallara porque no esta autorizado:

![Gateway 18](https://github.com/user-attachments/assets/760d7bf9-9e92-4f41-82f4-a391ae34cc30)

Vamos a la pestaña **Authorization** y vemos la configuración usando OAUTH 2.0, copiamos la clave secreta del cliente:

![Gateway 19](https://github.com/user-attachments/assets/243c7d5c-881b-4825-8619-d62ac246e491)

Bajamos y le damos la opción de crear un nuevo token, el cual usaremos:

![Gateway 20](https://github.com/user-attachments/assets/d9d4f415-be8c-478c-87a2-ed3c6649e264)

![Gateway 20b](https://github.com/user-attachments/assets/cb25061f-718a-4962-a63f-d62523d18fba)

![Gateway 22](https://github.com/user-attachments/assets/37e1146b-94d1-49d0-96b3-b117b22ff78a)

Volvemos a enviar la petición POST y sera satisfactoria:

![Gateway 23](https://github.com/user-attachments/assets/a5364f64-8ad9-432c-a1ce-7de1b012b40b)

Para los otros servicios (Cards y Loans) repetimos el proceso y debe ser exitoso:

![Gateway 24](https://github.com/user-attachments/assets/d64837c1-437f-4908-8e3a-0ad5a0352f5d)

Esta version del codigo es la V.7.1. del repositorio [V.7.1](https://github.com/nelsonortfan/MicroDockerSpringBoot/tree/V.7.1) 

# Autenticación por Roles

Ahora vamos a hacer la autenticacion por Roles. Empezamos en **Realm roles** en Keycloak  y creamos los roles de ACCOUNTS, CARDS y LOANS:

![Role 25](https://github.com/user-attachments/assets/06c520f8-d82d-4b59-8378-d25daa9c1a72)

![Role 26](https://github.com/user-attachments/assets/735985a8-6ccd-43a5-bfc3-b23c7ab504cf)

Luego vamos al cliente que creamos y seleccionamos la pestaña **Service accounts roles**:

![Role 28](https://github.com/user-attachments/assets/72faef39-a177-4150-b3f0-afd83c5b8c2d)

Y le asignamos los roles que creamos:

![Role 30](https://github.com/user-attachments/assets/0d6a0702-b478-46cb-8ae1-c7c8ee257e6d)

![Role 31](https://github.com/user-attachments/assets/f328aa67-4af3-4af8-883a-fcbdcd3368af)

Si tomáramos un token generado y lo pasáramos por una herramienta **JWT** veremos que los roles vienen en el Payload en la clave **realm_access**:

![Role 32](https://github.com/user-attachments/assets/fd016528-19cc-4b56-82d6-ee292a1a46c8)

Se modifica la aplicación de Gatewayserver para que se haga el control por roles y para que del token obtenga el rol. Algo interesante es que Spring Boot usa por configuración los roles usando el prefijo **"ROLE_"** por eso se agrega en la lógica para concatenarlo con lo que obtiene del token y así pueda saber el rol. Las modificaciones de este cambio se ven en la versión [V.7.2](https://github.com/nelsonortfan/MicroDockerSpringBoot/tree/V.7.2). 

# Registrar Cliente y Usuario Final

Este es el flujo comúnmente usando ya que existe el usuario final y una UI que hará que haga login para la creación del Token. Esto es Authorization Code. En este caso, al no tener una UI, usaremos POSTMAN para simularlo.

![imagen](https://github.com/user-attachments/assets/d9e39ef9-03fb-4521-9c0a-e4f0edad6e1c)

Comenzamos creando un nuevo cliente:

![Authortization Code 33](https://github.com/user-attachments/assets/43ce5f79-fe58-499a-8848-bcab07d3ec50)

Habilitamos la autenticación del cliente y el flujo de autenticación es el estándar:

![Authortization Code 34](https://github.com/user-attachments/assets/3285b62c-7bde-4b4c-be40-a98f5acd99e4)

En las urls, por el momento dejaremos en valor * que significa cualquiera para las opciones **Valid direct URIs** y **Web origins**, en la vida real se controla colocando los dominios específicos que queramos controlar:

![Authortization Code 35](https://github.com/user-attachments/assets/863dacdf-0d63-40ab-a659-3fe4d2513e4e)

Vemos la confirmación de la creación:

![Authortization Code 36](https://github.com/user-attachments/assets/dbac87e2-1561-4747-9775-0eaa2d0aaddb)

En la opción de **Credentials** veremos el secreto del cliente:

![Authortization Code 37](https://github.com/user-attachments/assets/31d9964e-e40a-4a65-ae3e-9b86af4c8710)

Ahora procedemos a crear un usuario en la opción Users:

![Authortization Code 38](https://github.com/user-attachments/assets/0fc3b1be-c6e2-4af4-9e82-19ae4de0978b)

![Authortization Code 39](https://github.com/user-attachments/assets/08f8c957-fd6e-4df2-8e3c-279716001c05)

Veremos que el usuario es creado:

![Authortization Code 40](https://github.com/user-attachments/assets/8c09e82d-90b5-48e4-a007-56836ec4a604)

En la opción de Credentials procedemos a crear un password, le quitamos la opción de temporal para que no tenga que modificarla:

![Authortization Code 41](https://github.com/user-attachments/assets/65f4ead9-9f52-4807-9db5-1fc62f7180b0)

![Authortization Code 42](https://github.com/user-attachments/assets/396cdb17-5bca-4382-a674-7c225bc8b9c1)

![Authortization Code 43](https://github.com/user-attachments/assets/8122acfb-a390-4133-8dfb-ed94ba31e088)

Luego sobre el usuario escogemos la pestaña **Role mappping** y le asignamos los roles que creamos con anterioridad:

![Authortization Code 44](https://github.com/user-attachments/assets/0236dee1-2831-44e9-8b20-f8103e6b82aa)

![Authortization Code 45](https://github.com/user-attachments/assets/0cd083a0-f905-4bfb-9378-1ba8b91be7a4)

![Authortization Code 46](https://github.com/user-attachments/assets/1f934883-468e-4584-9523-ea01788f45f5)

Abrimos la Collection de Postman y esta vez usaremos las peticiones que dicen AuthCode. Copiamos el secret del cliente y vemos que hay una variable state, la cual tiene un valor random y se usa para manejar ataques **CSRF**:

![Authortization Code 47](https://github.com/user-attachments/assets/9f4e8039-41e1-41f8-b35b-fb93daf51950)

Procedemos a generar el token y automáticamente se abrirá la pagina para autenticarnos con el usuario creado (antes de ello, cerrar todos los navegadores ya que lo estamos hacienndo desde POSTMAN simulando un cliente UI):

![Authortization Code 48](https://github.com/user-attachments/assets/55b1cbc3-ae0e-49c5-ac7e-58862a1ba7b7)

![Authortization Code 49](https://github.com/user-attachments/assets/36a71668-f9bd-4738-bae7-b241060150c0)

![Authortization Code 50](https://github.com/user-attachments/assets/67fdc403-9abb-4a7f-9ca3-3ab3d9d0dd63)

![Authortization Code 51](https://github.com/user-attachments/assets/c5697eba-2645-4546-9a40-fd38e05da580)

![Authortization Code 52](https://github.com/user-attachments/assets/574b14d1-2933-4dc1-9ec3-5696fc03e9c8)

Volvemos a hacer la petición POST con el token y ahora sera satisfactoria:

![Authortization Code 53](https://github.com/user-attachments/assets/3d17fd62-aa15-435d-b29c-ba009f27a210)

En esta parte no hay modificación de código, se usa la misma versión anterior.

# Docker Compose

Comenzamos actualizando los archivos pom.xml para dejar la versión **S12** de las imágenes, las creamos localmente en Docker y las subimos al repositorio DockerHub. Luego sobre el archivo de Docker Compose agregamos un servicio para crear una imagen de Keycloak:

![Docker 57a](https://github.com/user-attachments/assets/8d07d4be-59e1-4939-bfd2-61a9b6bc1617)

En los microservicios de Accounts, Loans y Cards, retiramos el mapeo de puertos para que no puedan estar expuestos al exterior y solo sea el Gateway el que puede acceder a el:

![Docker 57b](https://github.com/user-attachments/assets/defcf86e-692c-4a72-aee1-1d7642f9340a)

En el servicio de Gatewayserver, agregamos la variable de ambiente para que conecte con Keycloak. Dejamos el puerto 8080 ya que en la red interna ese es donde Keycloak inicializa:

![Docker 57c](https://github.com/user-attachments/assets/27c225b8-adc5-479d-ad21-8fdab9ac2726)

Luego, ejecutamos el comando para inicializar el docker compose con la opción **-d** para que lo haga por debajo sin tanta información a mostrar:

`docker compose up -d`

![Docker 57](https://github.com/user-attachments/assets/d45bbdb3-4eff-4f4d-9ca6-b8ebbc17447b)

Veremos que se crea en Docker:

![Docker 58](https://github.com/user-attachments/assets/a126ff30-559c-4fd1-8363-045b72da8efe)

Ya que el contenedor de Keycloak es uno nuevo, necesitamos hacer todas las configuraciones anteriores de crear clientes, roles y usuario para poder hacer las pruebas.

Una vez las pruebas sean finalizadas, se destruyen los contenedores:

`docker compose down`

![Docker 59](https://github.com/user-attachments/assets/61fd8bc5-546c-4fa3-b77e-e7ac320802f7)

La versión de este código esta en el repositorio con la versión [V.7.3](https://github.com/nelsonortfan/MicroDockerSpringBoot/tree/V.7.3)
 