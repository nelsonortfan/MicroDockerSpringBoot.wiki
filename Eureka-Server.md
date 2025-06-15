# Eureka Server

Es un servicio de descubrimiento de microservicios, lo que permite que se puedan comunicar internamente entre ellos. Para ello, se trabaja con la tecnología ofrecida por Spring Cloud denominada Eureka Server. Permite que los servicios se comuniquen con el y permite hacer escalamiento de manera automática sin necesidad de tareas manuales.

En los proyectos se agrega la dependencia de Eureka Server y en la clase principal se habilita para hacer uso, al igual que en el archivo de application.properties.

A diferencia de un Load Balancer, no se deben agregar manualmente mas nodos, ya que este servicio lo hace automaticamente, cumpliendo con estas 3 funcionalidades:

1. Descubrimiento del Servicio
2. Registro del servicio
3. Balanceo de carga (útil para escalamiento con muchos contenedores)

En los microservicios debemos agregar la dependencia del cliente de Eureka y apuntar en las propiedades al Server de Eureka Discovery. Si trabajamos de manera local la propiedad de **`preferIpAddress `**la dejamos en True para que use la IP local en vez de DNS (solo ambiente local en este caso). También agregamos en las propiedades de cada microservicio información de la App para que en el momento de verla en Eureka podamos saber de que se trata.

Al subir Eureka y tener los servicios registrados, veremos que tenemos la siguiente pantalla:

![Servicios Eureka](https://github.com/user-attachments/assets/97bbfa06-081f-4953-89e6-f3856763c957)

# Open Feign

Esta dependencia permite a los microservicios conectarse entre si mediante peticiones REST. Solo es necesario agregar la dependencia, definir una interfaz mostrando la url a la que se debe conectar e internamente Spring Boot hace lo necesario para comunicarnos. Dado que estamos registrados con Eureka, podemos pasar el nombre del servicio registrado. En este caso para Accounts, en la capa de Service, creamos un folder client y agregamos las interfaces para conectarnos a los otros servicios:

![imagen](https://github.com/user-attachments/assets/61e54f9a-0d15-4567-99c6-70a7762b5f47)

![imagen](https://github.com/user-attachments/assets/fc58f336-abe7-43fb-bbee-e21302798baf)

Si es el caso, se crean DTOs para manejar las respuestas. La idea es crear una respuesta conjunta desde Accounts para el cliente con una sola petición. Creamos la información en cada uno de los servicios:

![Accounts_1](https://github.com/user-attachments/assets/df2d660e-433b-40b2-87f4-d6604e68dbfc)

![Cards_2](https://github.com/user-attachments/assets/e56fba32-c3b2-48ff-a8d0-e5d4b8af58ca)

![Loans_3](https://github.com/user-attachments/assets/3a6cdc51-e38a-4476-9377-f686699b833b)

Luego si consultamos el nuevo endpoint creado en Accounts para consultar toda la información conjunta tendremos:

![fetch_4](https://github.com/user-attachments/assets/1ee8b96c-b7bd-4aef-aa55-cb9374e05f7b)

![Response_5](https://github.com/user-attachments/assets/76897750-705d-440f-a827-a5f9c234dcdf)

Se modifica el archivo docker compose en el perfil default y las configuraciones necesarias en el common-config para poder contenerizar los servicios. Esto se encuentra en la etiqueta [V.5.2](https://github.com/nelsonortfan/MicroDockerSpringBoot/tree/V.5.2)

