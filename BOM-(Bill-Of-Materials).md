- [BOM](#BOM)
- [Uso de Spring Cloud Gateway en proyectos](#Uso-de-Spring-Cloud-Gateway-en-proyectos)
- [Arquitectura Gateway Server](#Arquitectura-Gateway-Server)
- [Modificación de rutas](#Modificación-de-rutas)
- [Contenerización de los servicios](#Contenerización-de-los-servicios)

# BOM

Es un Edge Server, el cual sirve para que los clientes tengan un único punto de acceso a los microservicios. Este punto único puede usarse para controlar la seguridad de acceso a los microservicios, tener un servicio de Logging de los eventos que suceden centralizado y también para el control de rutas.