# Propiedades y Profiles


En este documento, veremos las diferentes maneras de acceder a propiedades externas y hacer uso de los Profiles en una aplicación Spring Boot.

- [Propiedades con @Value Anotación](#Propiedades-con-@Value-Anotación)
- [Propiedades con Environment Interface](#Propiedades-con-Environment-Interface)
- [Propiedades con @Configuration Properties](#Propiedades-con-Configuration-Properties)
- [Profiles](#Profiles)
- [Usando CLI](#Usando-CLI)
- [Usando JVM](#Usando-JVM)
- [Environment Variables](#Environment-Variables)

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

## Propiedades con Configuration Properties

Sobre el archivo de application.yml agregamos las siguientes propiedades bajo el sufijo de accounts:

![configuration properties en el yml](https://github.com/user-attachments/assets/536f1745-1451-46d4-826d-7de2d4eb4dd5)

Luego, creamos sobre el paquete de DTO un Record con los campos necesarios para que hagan el match con los campos definidos en el archivo yml:

![Record contactdetails](https://github.com/user-attachments/assets/f0d5cc07-9dcc-4f79-b5d4-9b1030b63bd4)

Es importante también colocar sobre la clase principal la anotación @EnableConfigurationProperties(value={AccountsContactInfoDto.class})

Creamos el método para ver los detalles:

![Metodo contact details](https://github.com/user-attachments/assets/b9f0f571-714a-494b-a171-d489cc3ad18b)

Finalmente, hacemos la solicitud desde Postman:

![Propiedad con ConfigurationProperties](https://github.com/user-attachments/assets/88bd4a55-8a6c-45e0-9857-43d096feb474)


## Profiles

Empezamos creando 2 archivos yml similares al que tenemos por **default**, con la diferencia que cada uno en su nombre tendrá el nombre del profile a usar:

![Archivos_profiles](https://github.com/user-attachments/assets/3da90d12-1b5e-42c0-b2a3-2dbc85b4723f)

Y en el archivo que teniamos inicial, agregamos los siguientes parámetros para hacer referencia a ellos y activar el Profile de QA con la opción **spring.profiles.active=qa** :

![modificacion archivo yml para agregando profiles](https://github.com/user-attachments/assets/b80ef678-586d-44f6-8470-24b789707d62)

Si arrancáramos la aplicación, veríamos los datos del archivo del Profile QA en Contact Details y en el build.version.

Adicional a esto, podemos activar el Profile y modificar los parámetros#  externos por medio de las siguientes 3 formas:

# Usando CLI

Para esta opción, en las opciones de ejecución del programa, buscamos la pestaña de **Program Arguments** y colocamos el Profile a activar y el valor de la variable a modificar precedido del valor --:

![CLI opciones](https://github.com/user-attachments/assets/becea87b-e25f-4c18-94a4-9d5d77827ff1)

Ejecutamos la aplicacion y veremos que el build.value toma un valor diferente al igual que el Contact Details tiene el que posee el Profile prod:

![version profile prd](https://github.com/user-attachments/assets/642ea771-df5d-408f-bf96-ddf90a4bcdf8)

![contact_info-prd](https://github.com/user-attachments/assets/508b1396-817c-43d0-ab45-3e4107389a98)

# Usando JVM

Para esta opción agregamos la opción de **VM options** y los parámetros que pasamos deben ser precedidos por la combinación **-D**, de esta manera pasamos lo siguiente:

![VM options pforile](https://github.com/user-attachments/assets/0fca05e2-075f-4c23-a4c7-d109dc60a790)

Arrancamos la aplicación de nuevo y vemos el valor del build.version y deberemos ver el valor actualizado:

![build version VM](https://github.com/user-attachments/assets/2ab72025-6a0c-4cce-8cea-619e071bcfe1)

# Environment Variables

Con esta opción, convertimos las propiedades a Variables de Ambiente. Se pasan las letras a mayúsculas y donde hayan puntos se pasan underscores. Por ejemplo la propiedad build.version seria BUILD_VERSION:

![environment variables parte 1](https://github.com/user-attachments/assets/e7cbda7c-9039-4cb4-9c98-36b5f8bb5d7d)

![environment variables parte 2](https://github.com/user-attachments/assets/d174ef01-de74-4a81-9ac0-5bbb78012992)

Al hacer la validación de la aplicación ejecutándose, veremos que el valor ha cambiado:

![build version env variables](https://github.com/user-attachments/assets/08b63ecb-d262-47e8-81f2-aaa5181285fb)

Ahora bien, si se tienen todas las opciones al mismo como se ve a continuación, se tomara por default la de CLI. Si no estuviera la del CLI se tomaría entonces la JVM Options. Finalmente la que menos tiene prioridad seria la de las Variables de Ambiente.

![3 profiles al tiempo 3 tecnicas](https://github.com/user-attachments/assets/3b41df0e-7d02-43ce-8879-82b2a3beb4a4)
