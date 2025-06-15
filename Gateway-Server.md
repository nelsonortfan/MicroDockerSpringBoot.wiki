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