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
