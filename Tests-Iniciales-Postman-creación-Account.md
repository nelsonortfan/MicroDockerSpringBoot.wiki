## TEST PARA CREAR UN ACCOUNT

Comenzamos desde Postman enviando la siguiente solicitud para crear una cuenta o Account:

![TestCreatePostman](https://github.com/user-attachments/assets/d5098b21-3144-41df-b377-14df0461dd3c)

Posteriormente ingresamos a la base de datos de H2 y revisamos la tabla Accounts:

![TestDBAccounts](https://github.com/user-attachments/assets/724a9469-e9ab-40b7-8412-cff8a5656521)

De igual manera revisamos la tabla Customer:

![TestDBCustomer](https://github.com/user-attachments/assets/fd8cc753-deb3-4f56-b81f-0a0566d2cfe8)

Si volvemos a enviar la misma petición, tendremos como respuesta la excepción esperada:

![TestCreatePostmanDuplicate](https://github.com/user-attachments/assets/98c7fc94-90c1-453a-892e-873a98c97af5)

### PRUEBAS CURL DESDE CMD

Para poder hacer las pruebas desde CMD en Windows con el comando curl, usamos la siguiente expresión:

curl -X POST http://localhost:8080/api/create ^
     -H "Content-Type: application/json" ^
     -d "{\"name\": \"Madan Reddy\", \"email\": \"tutorial@eazybytes.com\", \"mobileNumber\": \"4355437687\" }"

donde ^ se usa para agregar mas código en cambios de linea y mantenerlo organizado:

![Test Post Curl cmd parte 1](https://github.com/user-attachments/assets/acca90df-7717-4e1e-b636-42bf2aac7045)

Veremos que el resultado es similar al obtenido a Postman (en este caso se reinicio la App para no tener exception de cuenta ya existente):

![Test Post Curl cmd parte 2](https://github.com/user-attachments/assets/02938060-04bd-45d4-bc6c-4de6988b0243)
