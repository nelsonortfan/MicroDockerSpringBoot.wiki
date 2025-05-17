# Propiedades y Profiles


En este documento, veremos las diferentes maneras de acceder a propiedades externas y hacer uso de los Profiles en una aplicación Spring Boot.

- [Propiedades con @Value Anotación](#Propiedades-con-@Value-Anotación)
- [Propiedades con Environment Interface](#Propiedades-con-Environment-Interface)
- [Propiedades con @Configuration Properties](#Propiedades-con-@Configuration-Properties)

## Propiedades con @Value Anotación

Comenzamos creando una nueva propiedad en el archivo application.yml del microservicio Accounts para saber la versión de nuestro build:

![build version propiedad](https://github.com/user-attachments/assets/dcb6052b-a07a-4711-aff9-fc47fa8be99e)

Luego sobre la clase AccountsController debemos inyectar una variable tipo String que tomara este valor. Sobre ella colocar la anotación @Value("${build.version}") y luego creamos un método tipo GET que devuelva este valor.

![anotacion value en el controller](https://github.com/user-attachments/assets/dbec317f-8798-4404-ba02-fe74eb69caf8)

![metodo get para obtener build version](https://github.com/user-attachments/assets/3637a606-2dc6-46fd-b8a0-d33ff8f9e59a)

En el código se modifica el constructor del Controller para que no tome la variable que hemos creado. **Si se tiene mas de 1 constructor en la clase, se debe agregar específicamente la anotación @Autowired sobre el constructor que queremos inyectar**, en caso contrario no es necesario.

Desde Postman se hace la validación y se ve el valor leído:

![Propiedad postman con value](https://github.com/user-attachments/assets/081f9ae8-6aed-4ce9-994d-788591df6c0d)

## Propiedades con Environment Interface

Con esta aproximación, usamos la variable Environment de la libreria **org.springframework.core.env.Environment** para poder leer las variables del Sistema. Inyectamos una variable de este tipo:

![Variable Enviroment](https://github.com/user-attachments/assets/fe1f7089-5cb9-44bb-bb53-890c4a196c94)

Agregamos un método para retornar la variable. Podemos retornar otra variable como por ejemplo OS (la cual comentamos en el código por ahora):

![metodo java version](https://github.com/user-attachments/assets/0707d412-6290-4dab-a746-ab06a7d754c7)

Si vemos, en nuestro sistema no tenemos la variable JAVA_HOME, por eso usamos la de OS:

![Variable de ambiente sistema OS](https://github.com/user-attachments/assets/52ae85ca-52eb-4bca-93ba-43cba6d73ff0)

Usamos Postman para validar el valor de OS que efectivamente es **Windows NT**:

![postman variable ambiente OS](https://github.com/user-attachments/assets/61fd9526-e031-42fe-9494-e9c718656507)

## Propiedades con @Configuration Properties

Sobre el archivo de application.yml agregamos las siguientes propiedades bajo el sufijo de accounts:

![configuration properties en el yml](https://github.com/user-attachments/assets/536f1745-1451-46d4-826d-7de2d4eb4dd5)

Luego, creamos sobre el paquete de DTO un Record con los campos necesarios para que hagan el match con los campos definidos en el archivo yml:

![Record contactdetails](https://github.com/user-attachments/assets/f0d5cc07-9dcc-4f79-b5d4-9b1030b63bd4)

Es importante también colocar sobre la clase principal la anotación @EnableConfigurationProperties(value={AccountsContactInfoDto.class})

Creamos el método para ver los detalles:

![Metodo contact details](https://github.com/user-attachments/assets/b9f0f571-714a-494b-a171-d489cc3ad18b)

Finalmente, hacemos la solicitud desde Postman:

![Propiedad con ConfigurationProperties](https://github.com/user-attachments/assets/88bd4a55-8a6c-45e0-9857-43d096feb474)
