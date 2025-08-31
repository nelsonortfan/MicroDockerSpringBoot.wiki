# HELM

Helm es un administrador de paquetes para Kubernetes que simplifica la implementación y la gestión de aplicaciones al agrupar todos los manifiestos YAML necesarios en un único paquete llamado gráfico (chart) de Helm. Esta herramienta automatiza la creación, el empaquetado, la configuración y la distribución de aplicaciones, permitiendo a los usuarios definir, instalar y actualizar aplicaciones complejas de Kubernetes de manera estandarizada y eficiente.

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
