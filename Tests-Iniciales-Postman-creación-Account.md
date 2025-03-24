## TEST PARA CREAR UN ACCOUNT

Comenzamos desde Postman enviando la siguiente solicitud para crear una cuenta o Account:

![TestCreatePostman](https://github.com/user-attachments/assets/d5098b21-3144-41df-b377-14df0461dd3c)

Posteriormente ingresamos a la base de datos de H2 y revisamos la tabla Accounts:

![TestDBAccounts](https://github.com/user-attachments/assets/724a9469-e9ab-40b7-8412-cff8a5656521)

De igual manera revisamos la tabla Customer:

![TestDBCustomer](https://github.com/user-attachments/assets/fd8cc753-deb3-4f56-b81f-0a0566d2cfe8)

Si volvemos a enviar la misma petición, tendremos como respuesta la excepción esperada:

![TestCreatePostmanDuplicate](https://github.com/user-attachments/assets/98c7fc94-90c1-453a-892e-873a98c97af5)
