# HELM

Helm es un administrador de paquetes para Kubernetes que simplifica la implementación y la gestión de aplicaciones al agrupar todos los manifiestos YAML necesarios en un único paquete llamado gráfico (chart) de Helm. Esta herramienta automatiza la creación, el empaquetado, la configuración y la distribución de aplicaciones, permitiendo a los usuarios definir, instalar y actualizar aplicaciones complejas de Kubernetes de manera estandarizada y eficiente.

- [Instalando WordPress con Helm](#Instalando-WordPress-con-Helm)
- [Desinstalación Paquetes Helm](#Desinstalación-Paquetes-Helm)

# Instalando WordPress con Helm

Comenzamos verificando los paquetes que tenemos instalados usando el comando:

`helm ls`

<img width="977" height="246" alt="Helm 1" src="https://github.com/user-attachments/assets/d379e0c0-aff4-4baf-b838-0ff6c4d7d293" />

Procedemos ir a la documentación de Helm y buscamos la opción de Helm Search para buscar los pasos necesarios para instalar WordPress usando Helm:

<img width="1918" height="600" alt="Helm search 2" src="https://github.com/user-attachments/assets/b14704d7-d2dd-4604-a166-35e24e0c53d8" />

<img width="1918" height="600" alt="Helm search 3" src="https://github.com/user-attachments/assets/3a276167-aed9-47b9-bf86-e966ba9e5b1e" />

<img width="1903" height="600" alt="Helm search 4" src="https://github.com/user-attachments/assets/66a9220f-bf6d-466f-a494-ec511537cd0b" />

De la documentación vamos al repositorio mencionado:

<img width="1918" height="600" alt="Helm search 5" src="https://github.com/user-attachments/assets/6027deec-7027-490f-b429-358abfc8dd99" />

Buscamos el paquete para instalar WordPress:

<img width="1918" height="600" alt="Helm search 6" src="https://github.com/user-attachments/assets/6d019c14-663c-4671-9cda-f54711d13842" />

Sobre el paquete damos click en Install para ver las instrucciones:

<img width="1918" height="600" alt="Helm search 7" src="https://github.com/user-attachments/assets/857df5ed-42ee-4bb8-90f4-b2175f196651" />

<img width="700" height="500" alt="Helm search 8" src="https://github.com/user-attachments/assets/48eeb9e5-d6de-48e3-a556-987ca04cd089" />

Antes de ello, iniciamos la consola UI de K8s:

<img width="1296" height="278" alt="Helm search 9" src="https://github.com/user-attachments/assets/963c35a1-e55a-479a-a495-6597334410b0" />

Al intentar acceder por la url vemos que no funciona, miramos los Pods de la UI y el log del pod que esta fallando:

<img width="1918" height="600" alt="error log pod 11" src="https://github.com/user-attachments/assets/d1143dc2-4b8e-4cd6-9968-5d34fadc654d" />

Miramos este pod especificamente y lo eliminamos para que se cree uno nuevo y se arregle el problema:

<img width="1255" height="373" alt="eliminar pod k8s 12" src="https://github.com/user-attachments/assets/42ce82ee-c3cf-4df4-ab2b-8b11694dabc7" />

Validamos que ahora si esten todos los pods de la UI de K8s funcionando:

<img width="1192" height="323" alt="verificacion UI K8s Pods 13" src="https://github.com/user-attachments/assets/fce6711a-b03f-4e5d-b582-33771c0dc349" />

Ingresamos a la url en el navegador y con el token que tenemos creado con anterioridad en la configuración de Kubernetes:

<img width="1918" height="600" alt="ingreso UI k8s 14" src="https://github.com/user-attachments/assets/6f1cf6d4-1dd1-4777-a9f1-be9fbb719345" />

Por el momento veremos que no tenemos ningún Deployment lo cual es lo que esperabamos:

<img width="1918" height="600" alt="verificacion inicial deployment UI 15" src="https://github.com/user-attachments/assets/06e8a751-d1c4-4465-8065-9fbef9e5da32" />

Ejecutamos los pasos de la instalación de WordPress que vimos con anterioridad:

<img width="1918" height="600" alt="instalacion wordpress en k8s 16" src="https://github.com/user-attachments/assets/a73ba13c-2226-42e7-82a5-fa82b3bbbb78" />

Dado que se deben ejecutar algunos comandos que son Unix, abrimos Gitbash y ejecutamos los comandos mostrados para ver las urls de acceso a WordPress y también los pods que se están ejecutando:

<img width="1395" height="392" alt="verificacion urls de wordpress 17" src="https://github.com/user-attachments/assets/bc6f9513-597a-4535-978d-34d04c8b0e02" />

También hacemos lo mismo para ver el usuario y password para conectarnos como administradores:

<img width="1167" height="245" alt="usuario y password wordpress 18" src="https://github.com/user-attachments/assets/56516cbb-f685-492c-b260-b917da478a89" />

Ingresamos con estas credenciales en la url de administración:

<img width="1910" height="600" alt="url admin ingreso 19" src="https://github.com/user-attachments/assets/d6e2cd47-fb10-43ec-987d-1762bd7e6ef0" />

<img width="1918" height="600" alt="Consola admin wordpress 20" src="https://github.com/user-attachments/assets/8cb741c1-c0d6-4567-9e12-73a7d4a03e22" />

Si miramos ahora en la UI de K8s, veremos el deployment, el replicaset, service, pods, configmaps y secrets de WordPress:

<img width="1918" height="600" alt="deployment wordpress UI k8s 21" src="https://github.com/user-attachments/assets/4789d819-f6c1-4533-a899-60f95a16504d" />

<img width="1916" height="600" alt="pods K8s UI wordpress 22" src="https://github.com/user-attachments/assets/40e33cd7-4023-4409-b5af-a369f9242dd5" />

<img width="1918" height="600" alt="replicaset k8s UI wordpress 23" src="https://github.com/user-attachments/assets/485b1dde-b02c-489b-b227-03208c313129" />

<img width="1918" height="600" alt="service UI K8s wordpress 24" src="https://github.com/user-attachments/assets/22150f6c-f078-4463-ae0a-4bfc2a34bc50" />

<img width="1918" height="600" alt="configmap UI K8s wordpress 25" src="https://github.com/user-attachments/assets/967b2c82-9c6f-4b32-b218-8e0addea33a7" />

<img width="1918" height="600" alt="secrets UI K8s wordpress 26" src="https://github.com/user-attachments/assets/9b0b9056-8a70-4561-a1da-ad3f720561a0" />

Ahora procedemos a ejecutar el comando `helm env` el cual nos devolverá variables de ambiente de las cuales nos interesa **HELM_CACHE_HOME** ya que contiene la ubicación donde esta el paquete de WordPress:

<img width="1087" height="600" alt="Helm env 27" src="https://github.com/user-attachments/assets/e1add28e-fb9f-4269-90af-6e106258d1d3" />

Vamos a la ruta y copiamos el archivo comprimido que tiene el nombre de** WordPress**:

<img width="1423" height="465" alt="folder wordpress zip 28" src="https://github.com/user-attachments/assets/c4be6a7b-6a48-47d8-a41d-cd77389cb063" />

Lo copiamos en otro lugar y lo descomprimimos para ver la estructura del paquete:

<img width="1413" height="542" alt="estructura wordpress descomprimido 29" src="https://github.com/user-attachments/assets/2d02839b-225a-4cc2-b1a9-65c0a089750f" />

El primer archivo que vemos es **Chart.yaml** que contiene la metainfo sobre el Helm Chart:

<img width="1172" height="1017" alt="chart archivo 30" src="https://github.com/user-attachments/assets/eafecdb3-b778-4d24-9036-ad86c683c51f" />

El siguiente archivo a revisar es **values.yaml** que contiene los valores dinámicos que se pasan al Chart:

<img width="1212" height="1018" alt="values archivo 31" src="https://github.com/user-attachments/assets/c1af4d64-b6d3-4106-82c1-03a215f64fff" />

A continuación ingresamos al folder **charts** y vemos los otros charts del cual el chart principal depende:

<img width="1413" height="368" alt="folder chart 32" src="https://github.com/user-attachments/assets/71b6ecf8-70c9-4996-9029-78a49b211417" />

Por ejemplo, vemos que esta el chart de **MariaDB**. Si ingresamos a ese Chart veremos su configuración y estructura:

<img width="1402" height="541" alt="folder mariaDB  ejemplo 33" src="https://github.com/user-attachments/assets/a2d3850e-6107-4f43-9f6f-e1a86cb78ff3" />

Volviendo al Chart de WordPress, vamos al folder templates donde estan los archivos manifest en formato .yml donde se tienen las plantillas de configuración:

<img width="1401" height="600" alt="folder **templates** de wordpress 34" src="https://github.com/user-attachments/assets/46398710-b77e-4790-a238-1ac4c6c9c58d" />

por ejemplo, tenemos el archivo deployment y secrets:

<img width="1483" height="1015" alt="deployment de templates 35" src="https://github.com/user-attachments/assets/d2b70c06-4d8b-43eb-a9f9-61b691adcb5b" />

<img width="1813" height="732" alt="secrets de templates 36" src="https://github.com/user-attachments/assets/f86123c4-1a65-40e5-a580-ffe3d33841c7" />

# Desinstalación Paquetes Helm

Si queremos desinstalar un paquete Helm de nuestro K8s, tenemos que buscar su nombre con el comando `helm ls` y luego con el comando `helm uninstall **nombre_paquete**` lo desinstalamos:

<img width="1703" height="260" alt="desinstalacion wordpress 37" src="https://github.com/user-attachments/assets/9cec6bea-a962-4a86-ae4a-ba144a900ac2" />

Veremos que en Docker Desktop solo se tienen las imagenes:

<img width="1918" height="600" alt="imagenes wordpress 38" src="https://github.com/user-attachments/assets/1357bc56-fd17-4217-885b-9bc4092c3618" />

Pero ya no estaran los contenedores:

<img width="1918" height="600" alt="contenedores sin wordpress 39" src="https://github.com/user-attachments/assets/0c9b2493-5eb7-450f-a463-e41fc89f8681" />

Detenemos la consola UI por la consola de comandos y con esto terminamos esta configuración.
