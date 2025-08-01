- [BOM](#BOM)
- [Uso de Spring Cloud Gateway en proyectos](#Uso-de-Spring-Cloud-Gateway-en-proyectos)
- [Arquitectura Gateway Server](#Arquitectura-Gateway-Server)
- [Modificación de rutas](#Modificación-de-rutas)
- [Contenerización de los servicios](#Contenerización-de-los-servicios)

# BOM

Esta opción se usa para administrar desde un archivo pom.xml centralizado todas las propiedades y versiones de las dependencias que son comunes entre todos los microservicios, así como los plugins y Tags usados para crear las imágenes Docker. Reduce el esfuerzo de actualizaciones y adicional evita conflictos de versiones entre microservicios.

Para su uso, creamos un proyecto desde la pagina de Spring Boot con las siguientes características pero sin ninguna dependencia a usar:

* **Name:** eazy-bom
* **Language:** Java
* **Group:** com.eazybytes
* **Type:** Maven
* **Artifact:** eazy-bom
* **Package Name:** com.eazybytes.eazybom
* **Java:** 21
* **Packaging:** jar