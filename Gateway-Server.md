- [Gateway Server](#Gateway-Server)
- [Uso de Spring Cloud Gateway en proyectos](#Uso-de-Spring-Cloud-Gateway-en-proyectos)
- [Arquitectura Gateway Server](#Arquitectura-Gateway-Server)
- [Modificación de rutas](#Modificación-de-rutas)
- [Contenerización de los servicios](#Contenerización-de-los-servicios)

# Gateway Server

Es un Edge Server, el cual sirve para que los clientes tengan un único punto de acceso a los microservicios. Este punto único puede usarse para controlar la seguridad de acceso a los microservicios, tener un servicio de Logging de los eventos que suceden centralizado y también para el control de rutas.

Otras funcionalidades que tiene es el control de recuperación de microservicios ante fallas, uso de servicio de caches, control de excepciones, modificación de requests y response desde y hacia los clientes, control de cantidad de peticiones, autenticación y autorización:

![imagen](https://github.com/user-attachments/assets/64189c58-1c09-4d53-b413-058bee0c1c2a)

Anteriormente en Spring se usaba la libreria **Zuul** pero ahora se prefiere usar **Spring Cloud Gateway** gracias a su fácil integración con Eureka Server, servicios de no bloqueo e integración con servicios de recuperación como Circuit Breaker (ademas que esta basado en servicios reactivos como WebFlux).

## Uso de Spring Cloud Gateway en proyectos

Para hacer uso de este servicio, se debe agregar la libreria **Gateway Spring Cloud Routing (Reactive Gateway)**. Para ello se crea un proyecto denominado gatewayserver con las siguientes dependencias que tiene relacion con Eureka Server (pasa usar los servicios descubiertos de este ultimo) y con el Config Server para leer las propiedades:

* Gateway Spring Cloud Routing (Reactive Gateway)
* Eureka Discovery Client
* Config Client Spring Cloud
* Spring Boot actuator
* Spring Boot Dev Tools (solo para ambientes no productivos)

En el archivo **_application.yml_** del proyecto se configura la conexion con Eureka para usar los servicios descubiertos colocando el valor de **True** en la propiedad **spring.cloud.gateway.discovery.locator.enabled** al igual que las otras propiedades para conectarse a Eureka Server y Config Server. Esto esta en el Tag V.6.0 del repositorio.

## Arquitectura Gateway Server

La arquitectura de Gateway Server permite recibir las peticiones, validar si tienen los endpoints correctos, filtrarlos, agregarles en el request o en el response informacion en las cabeceras  o Headers lo que se interactua con el cliente:

![imagen](https://github.com/user-attachments/assets/62dbcc46-f11e-4a13-9c37-8eb663143029)

En el proyecto para poder arrancar los microservicios y el Gateway se deben iniciar los servicios en el siguiente orden:

1.  Inicio del Config Server
2.  Inicio del Eureka Server
3.  Inicio de los microservicios
4.  Inicio de Gateway Server

## Modificación de rutas

Cuando iniciamos el Gateway Server si miramos en el actuator veremos un link para ver como maneja las rutas y las redirige a un Load Balancer (LB) con los nombres de los servicios registrados en Eureka Server:

![imagen_1_rutas](https://github.com/user-attachments/assets/86595dd2-ec27-4caf-84ae-eccdc25f8cd7)

Sin embargo, podemos modificar la url con la que puede vernos el cliente, para ello modificamos la clase Main y agregamos el siguiente Bean para que se manejen las rutas y se redireccionen de acuerdo a las rutas correspondientes:

![imagen](https://github.com/user-attachments/assets/4d13a247-c26b-4c62-be70-cf8baf9fc4e1)

También podemos deshabilitar el descubrimiento hecho por Eureka y como resultado las rutas finales desde el actuator queda así:

![imagen_2_rutas](https://github.com/user-attachments/assets/9f171057-f0f8-49b0-9958-18eea26bbc7e)

### Contenerización de los servicios

Vemos las imágenes iniciales que tenemos en nuestro Docker local:

![imagenes_iniciales_3](https://github.com/user-attachments/assets/840035e7-f578-4a38-b939-71d3126b1fcb)

Modificamos los archivos pom.xml de cada proyecto y desde el comando de Maven creamos cada contenedor como por ejemplo con Accounts:

![imagenes_iniciales_4](https://github.com/user-attachments/assets/97d84bed-ae0c-4480-b251-a0e6fcf6eeee)

Al final tendremos las siguientes imágenes:

![imagenes_iniciales_5](https://github.com/user-attachments/assets/dd7e4e4e-c0b6-464a-9a34-39b872ba7abb)

Posteriormente las podemos enviar por medio de un Push a nuestro repositorio en Docker Hub:

![imagenes_iniciales_6](https://github.com/user-attachments/assets/da7afa0e-1383-46c5-9f1f-179b656a9337)

![imagenes_iniciales_7](https://github.com/user-attachments/assets/e937139f-d22b-4ec6-bec9-cb51074314fa)

Y veremos en cada una de ellas la version o etiqueta correspondiente, en este caso es **S9**:

![imagenes_iniciales_8](https://github.com/user-attachments/assets/c555150f-f26c-4f22-83e6-42a142cbf538)

Para construir nuestro Docker Compose file, primero tenemos que hacer que los microservicios tengan un Health Check, razon por la cual lo copiamos del servicio de Eureka como referencia:

![hc 1 antes docker compose](https://github.com/user-attachments/assets/4dc400f7-b974-4929-ac48-16afdeaa4ff8)

Se hace el cambio por ejemplo en Accounts teniendo en cuenta que el puerto del servicio es 8080:

![hc 2 antes docker compose](https://github.com/user-attachments/assets/5d6919a0-c63a-4998-8696-0bcd999ef29e)

Se repite lo mismo con los otros microservicios de Loans y Cards.

Ahora se crea en el Docker Compose el servicio para Gateway Server y se pone que solo arranque cuando los microservicios tengan un Health Check exitoso:

![hc 3 antes docker compose](https://github.com/user-attachments/assets/23af1561-5e94-4cca-ba93-cbac562d5415)

Con esto, ya podemos ejecutar el comando **`docker compose up -d`** para ver la creación de los servicios en Docker:

![docker compose 1](https://github.com/user-attachments/assets/dd7edbfa-a07f-48c9-be5e-9cdbfda89523)

Se ve que hasta que los microservicios esten arriba se crea el Gateway Server:

![docker compose 2](https://github.com/user-attachments/assets/1b85db88-ddb5-46f4-b963-3587a109408e)

De igual forma se ve que están arriba en el Docker:

![docker compose 3](https://github.com/user-attachments/assets/7a00d154-f1b7-4d60-9014-62752493c5cf)

Se envía una solicitud desde Postman con la nueva URL configurada en el Bean de las rutas para traer toda la información de los servicios (pasos previos de creación de data en ACCOUNTS, LOADS y CARDS mediante requests desde Postman):

![docker compose 4](https://github.com/user-attachments/assets/554c9726-6179-4d14-b3c6-d9186bd50280)

En los Logs de Accounts se ve la interacción con el servicio:

![docker compose 5](https://github.com/user-attachments/assets/4a95fee6-03de-4388-984b-e8a42d263a11)

Finalmente, para apagar los contenedores y eliminarlos (Las imágenes siguen existiendo en nuestro Docker ya que son las plantillas, no las instancias) se ejecuta el comando **`docker compose down`**: 

![docker compose 6](https://github.com/user-attachments/assets/220e1aee-4dc0-41ea-98fa-8c3d259321ab)

**Bibliografía:**

* Curso Udemy EazyBytes Microservicios 
