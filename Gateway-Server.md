# Gateway Server

Es un Edge Server, el cual sirve para que los clientes tengan un único punto de acceso a los microservicios. Este punto único puede usarse para controlar la seguridad de acceso a los microservicios, tener un servicio de Logging de los eventos que suceden centralizado y también para el control de rutas.

Otras funcionalidades que tiene es el control de recuperación de microservicios ante fallas, uso de servicio de caches, control de excepciones, modificación de requests y response desde y hacia los clientes, control de cantidad de peticiones, autenticación y autorización:

![imagen](https://github.com/user-attachments/assets/64189c58-1c09-4d53-b413-058bee0c1c2a)

Anteriormente en Spring se usaba la libreria **Zuul** pero ahora se prefiere usar **Spring Cloud Gateway** gracias a su fácil integración con Eureka Server, servicios de no bloqueo e integración con servicios de recuperación como Circuit Breaker.

## Uso de Spring Cloud Gateway en proyectos

Para hacer uso de este servicio, se debe agregar la libreria 