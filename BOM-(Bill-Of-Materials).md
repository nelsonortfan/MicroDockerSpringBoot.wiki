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

Una vez creado, eliminamos el folder **src** con todo su contenido ya que no vamos a tener ninguna codificación para este modulo. 

Borramos la etiqueta **<Parent>** y su contenido y la reemplazamos por lo siguiente:

<img width="1778" height="500" alt="imagen" src="https://github.com/user-attachments/assets/a7caf037-ad93-4fa3-a85f-56a5a945f6b2" />

Agregamos ahora en la propiedad **<properties>** los valores que serán comunes para los microservicios:

<img width="1778" height="500" alt="imagen" src="https://github.com/user-attachments/assets/35e90780-f907-49d7-8e8f-769953082c6b" />

La primera propiedad es un modulo que crearemos mas tarde para tener código común centralizado.

Luego Agregamos la siguiente configuración de **<dependencyManagement>** donde colocamos todas las dependencias que usan los microservicios:

<img width="1200" height="700" alt="imagen" src="https://github.com/user-attachments/assets/f26b6fa6-6620-4534-9931-9fc28b5b0476" />

En la opción de **<dependencies>** dejamos una dependencia que sea transversal a todos los microservicios, que es la de Spring test:

<img width="900" height="300" alt="imagen" src="https://github.com/user-attachments/assets/95973445-89d6-427f-910c-3f8d70980f8a" />

Abrimos ahora el archivo pom.xml de Accounts y modificamos la etiqueta **<parent>** para que quede de la siguiente manera, colocando como versión la misma que tiene el proyecto BOM:

<img width="1262" height="488" alt="imagen" src="https://github.com/user-attachments/assets/c6156eff-35f3-4685-a8df-e7d017485e1d" />

En las <dependencies> de Accounts, lo que hacemos es cambiar la version explicita por la propiedad que nombramos en BOM:

<img width="1262" height="932" alt="imagen" src="https://github.com/user-attachments/assets/32183855-5108-480f-8b36-017049615777" />



