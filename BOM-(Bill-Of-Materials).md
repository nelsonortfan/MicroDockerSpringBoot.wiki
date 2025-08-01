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

Creamos el siguiente proyecto en Spring Boot con las dependencias que necesita el código para trabajar:

<img width="1857" height="500" alt="modulo 5" src="https://github.com/user-attachments/assets/3be1d40b-6776-412e-8762-c79b0a27938a" />

Lo importamos a nuestro proyecto con los otros microservicios:

<img width="738" height="691" alt="modulo 7" src="https://github.com/user-attachments/assets/742016b5-569d-4e71-81bc-13882eb182d3" />

Lo movemos al proyecto Bom para que quede como un modulo:

<img width="818" height="287" alt="modulo 8" src="https://github.com/user-attachments/assets/57abd927-06e5-42e7-a916-37d99dfcb5f0" />

En el archivo pom.xml de eazy-bom, lo agregamos como un modulo de esta manera:

<img width="1253" height="223" alt="imagen" src="https://github.com/user-attachments/assets/2d4bbdda-7240-454d-81c7-2e94483b35b4" />

En el archivo pom.xml de commons, modificamos el parent para que quede de la siguiente forma:

<img width="1865" height="500" alt="imagen" src="https://github.com/user-attachments/assets/a5d877a1-b594-4689-b420-76abb77e6528" />

Eliminamos la clase principal de java y la clase principal de pruebas del proyecto de **commons**.

De ese mismo archivo pom.xml retiramos todo lo de plugins y adicional agregamos una nueva dependencia que nos ayudar con lo requerido para la clase que vamos a pasar:

<img width="1273" height="500" alt="imagen" src="https://github.com/user-attachments/assets/56d0eabb-c434-457b-8a69-1060c4dadc15" />

Creamos un nuevo paquete dto y pegamos la clase ErrorResponseDto que queremos dejar centralizada:

<img width="1512" height="500" alt="imagen" src="https://github.com/user-attachments/assets/94ac3d8b-9954-41f3-ab30-0eb839afe103" />

Abrimos el archivo pom.xml de **Accounts** e importamos esta nueva librería en las dependencias:

<img width="1918" height="500" alt="modulo con Accounts 9" src="https://github.com/user-attachments/assets/10231734-5ed5-4c2e-a424-fc3910d44cd2" />

Borramos la clase ErrorResponseDto de Accounts y hacemos las importaciones desde la libreria common en los Controllers y GlobalException donde es requerido:

Construir la imagen de Accounts:

<img width="1917" height="500" alt="imagen docker cards ok 12 " src="https://github.com/user-attachments/assets/2d322da7-420d-4429-8260-61437626070a" />

Repetir el proceso para **Cards** y **Loans**.

Creamos las imágenes y ejecutamos el docker compose:

<img width="1918" height="511" alt="docker compose 15" src="https://github.com/user-attachments/assets/c8831681-3ba6-403d-9ff1-5b2b8dcb016d" />

Todo funciona OK, salvo el servicio Accounts que arroja el siguiente error y por ende el servicio Gateway no puede iniciar:

<img width="1918" height="500" alt="error feign client section 20" src="https://github.com/user-attachments/assets/f19424e0-131c-471b-822d-cde19b117d22" />

Para arreglar este problema, en el servicio Accounts agregamos el parametro entre comillas para la anotacion @RequestParam de las interfaces de Feign:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/0193f5e0-24e9-4f18-a10f-3c79754a811b" />

Volvemos a ejecutar y esta vez funciona correctamente.

**NOTA:** La prueba debe hacerse con todos los microservicios funcionando con la sincronizacion de Docker Compose. Si se trata de crear una imagen de Accounts aislada sin conexión a ConfigServer por la red interna de Docker definida en Docker Compose, no encontrara las propiedades y fallara al ejecutarse. Incluso si solo trata de ejecutarse localmente:

<img width="1918" height="500" alt="final error" src="https://github.com/user-attachments/assets/270db93e-9e7c-485f-8c89-4032e369cadb" />
