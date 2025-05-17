# Propiedades y Profiles


En este documento, veremos las diferentes maneras de acceder a propiedades externas y hacer uso de los Profiles en una aplicación Spring Boot.

- [Propiedades con @Value Anotación](#Propiedades-con-@Value-Anotación)
- [Propiedades con Environment Interface](#Propiedades-con-Environment-Interface)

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
