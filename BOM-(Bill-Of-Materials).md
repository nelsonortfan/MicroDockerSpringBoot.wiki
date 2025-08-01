- [BOM](#BOM)
- [Shared Libraries](#Shared-Libraries)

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

Borramos del pom.xml de Accounts la configuración de <dependencyManagement> ya que la heredara de BOM. Finalmente modificamos la versión del **tag** de la imagen usando las propiedades del BOM:

<img width="1275" height="927" alt="imagen" src="https://github.com/user-attachments/assets/56a61e97-a375-4712-b80e-ebc8216e518d" />

Repetir el mismo proceso que hicimos para Accounts para el resto de los microservicios.

Se recargan todos los proyectos con Maven. Procedemos a construir la imagen del servicio Config Server para ver que funciona todo correctamente y que no afecta el uso de BOM:

<img width="1862" height="500" alt="imagen 1" src="https://github.com/user-attachments/assets/5fd7cbe7-e863-46cb-9ce0-bb39d8526c4a" />

En Docker vemos la imagen creada exitosamente:

<img width="1918" height="500" alt="imagen 2" src="https://github.com/user-attachments/assets/9027886a-527d-45da-9f51-e52c60d0eb44" />

La ejecutamos:

<img width="1855" height="500" alt="imagen 3" src="https://github.com/user-attachments/assets/f7ba9546-6359-418e-8812-823d641f91a0" />

Si se desea, en cada microservicio se puede colocar la versión explicita que queramos para que no herede de la definida en BOM.

# Shared Libraries

Otro uso que se le da a BOM es tener código repetido centralizado como una librería común. En este caso tomaremos la clase ErrorResponseDto que se repite en los servicios Accounts, Cards y Loans. Para que esto sea posible, se usara un proyecto de Maven con varios módulos. 