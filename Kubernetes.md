# Instalación y Configuración Kubernetes usando Docker Desktop

Comenzamos abriendo Docker Desktop y vamos a la opción de Settings, elegimos posteriormente Kubernetes (K8s) y lo habilitamos dando click en Apply & Restart. Veremos que se habilita la cinta de Kubernetes en la parte inferior izquierda: 

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/6f1da487-337c-4145-b0f8-6270034b05ac" />

<img width="1918" height="600" alt="K8s 2" src="https://github.com/user-attachments/assets/a1128037-fd6d-4f9e-8959-1b34efc79ec9" />

<img width="1918" height="600" alt="K8s 3" src="https://github.com/user-attachments/assets/0c7db81b-a653-419b-8b23-98fd652052aa" />

Esperamos hasta que ya se este ejecutando:

<img width="1918" height="600" alt="K8s 4" src="https://github.com/user-attachments/assets/d6653e35-7483-4d62-99bf-2e316a92cbe4" />

Para validar la instalación, ejecutamos los siguientes comandos y deben ser exitosos:

* `kubectl config get-contexts`
* `kubectl get-clusters`
* `kubectl use-context docker-desktop`
* `kubectl get nodes`

<img width="1482" height="506" alt="K8s 5" src="https://github.com/user-attachments/assets/0cec681a-acb1-4493-a9a1-61801e6290dd" />

# Instalación Helm

Necesitaremos tener instalado Helm para más adelante administrar los paquetes que ayuden a distribuir los archivos Manifest de manera rápida. Para ello antes de instalar Helm, instalamos Chocolatey:

<img width="1918" height="600" alt="Instalacion Chocolatey 6" src="https://github.com/user-attachments/assets/f8b0305b-8a1e-44f0-87c7-dd853ada8444" />

Procedemos a instalar Helm con el comando `choco install kubernetes-helm`:

<img width="1918" height="600" alt="instalacion Helm 7" src="https://github.com/user-attachments/assets/3090eee8-64b4-49e8-bc7d-9847ed4c397f" />

Validamos que se reconozca el comando helm mirando su versión:

<img width="1401" height="350" alt="verificacion helm 8" src="https://github.com/user-attachments/assets/2a30d750-b993-4999-9269-b07126e962ed" />

# Configuración UI de K8s

Para configurar la UI de K8s, debemos ir al siguiente repositorio (https://github.com/kubernetes/dashboard) y ejecutar los comandos que se muestran a continuación:

* `helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/`
* `helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard --create-namespace --namespace kubernetes-dashboard`

<img width="1365" height="581" alt="repo UI for k8s 9" src="https://github.com/user-attachments/assets/8eb5a14e-920a-4acf-a406-653375ee886b" />

<img width="1918" height="600" alt="instalacion UI k8s comandos repo 10" src="https://github.com/user-attachments/assets/0e6f7329-488e-4f02-ae56-01180e541043" />

Ejecutamos el siguiente comando para iniciar la consola según los resultados obtenidos:

`kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard-kong-proxy 8443:443`

<img width="1487" height="291" alt="Inicio UI 11" src="https://github.com/user-attachments/assets/19f0663b-4891-4d7d-8e1d-b22f2ba56ac6" />

Accedemos a la url a través del navegador, le damos continuar con la configuración ya que este error es por el puerto Https:

<img width="1918" height="600" alt="acceso https UI 12" src="https://github.com/user-attachments/assets/23a59f64-bf56-4b8c-8bbd-c7d069d9a43d" />

Aquí veremos que se nos pide un **Token**:

<img width="1918" height="600" alt="acceso https UI 13" src="https://github.com/user-attachments/assets/8b0cc200-1375-4dcb-852d-d923774d4466" />

Sin embargo, antes de obtener el token, debemos crear un usuario. Podemos basarnos en la documentacion de K8s que nos llevara a un repo para ver los pasos a ejecutar (https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/):

<img width="1918" height="600" alt="crear Usuario 14" src="https://github.com/user-attachments/assets/cb27e65d-02b7-4437-83e8-680226e08e9c" />

De acuerdo con el repositorio debemos crear un archivo .yaml copiando la configuracion del usuario a crear:

<img width="1918" height="600" alt="crear Usuario 15" src="https://github.com/user-attachments/assets/a7fa7f67-35e9-4bb0-a35e-40b3d6755f92" />

Creamos nuestro archivo:

<img width="1036" height="530" alt="archivo yaml crear usuario y roles 16" src="https://github.com/user-attachments/assets/cffd2be9-9aa8-48f5-a2a1-e0db786e1c42" />

Desde la ventana de comandos ejecutamos el comando:

`kubectl apply -f dashboard-adminuser.yaml`

<img width="1226" height="265" alt="ejecucion archivo yaml crear usuario 17" src="https://github.com/user-attachments/assets/b5b9ca2e-f418-4797-913c-53722475ca48" />

Ahora ejecutaremos el comando `kubectl -n kubernetes-dashboard create token admin-user` donde el -n hace referencia al namespace, en este caso el que tenemos default:

<img width="1918" height="608" alt="crear token user 18" src="https://github.com/user-attachments/assets/d6160722-4346-4cc5-bb8f-a586932be93f" />

Obtenemos el token al ejecutar el comando:

<img width="1917" height="367" alt="token usuario 19" src="https://github.com/user-attachments/assets/bb5f71fa-c92d-472b-b4c5-54be9a31f926" />

Pegamos ese token en el navegador y podremos acceder a la UI de K8s:

<img width="1918" height="600" alt="ingreso con token A 20" src="https://github.com/user-attachments/assets/9e4059e9-a067-40fa-bcfd-e9c314c39bda" />

<img width="1918" height="600" alt="ingreso con token B 21" src="https://github.com/user-attachments/assets/2848741a-76be-4872-aed1-a85e3432d3f3" />

Si vemos en el Mapeo de Rol de Cluster veremos nuestro usuario creado. Si hacemos click en el veremos los detalles:

<img width="1918" height="600" alt="detalles cuenta user 21" src="https://github.com/user-attachments/assets/a6d8fd87-b167-4625-878c-6382693bb668" />

<img width="1918" height="600" alt="detalles cuenta user 22" src="https://github.com/user-attachments/assets/b8b740a6-1daa-46c1-a739-f9baea9f365c" />

Sin embargo, el problema es que para cada inicio de sesión tocaría generar un token y esto no es algo practico. Razón por la cual al ver la documentación vemos que podemos crear uno como un Secret que podamos usar indefinidamente:

<img width="1918" height="600" alt="secreto usuario 23" src="https://github.com/user-attachments/assets/c387ad24-4670-40e3-8143-6f1cfff46994" />

Creamos nuestro archivo secret.yaml con esta configuración:

<img width="688" height="222" alt="secreto usuario 24" src="https://github.com/user-attachments/assets/2798465a-3ffe-4b06-8a0a-3600f7dc0003" />

Enviamos esta configuración hacia K8s:

<img width="1085" height="260" alt="secreto usuario 25" src="https://github.com/user-attachments/assets/5f7e7c66-452b-4108-87e5-2336655a3a75" />

Para ver el token, ejecutamos el comando que mostraba la documentación. Sin embargo, toca desde la terminal de Git Bash ya que tiene comandos linux y reconoce el comando base64, caso que en Windows no esta:

<img width="1918" height="315" alt="obtener token usando terminal linux 26" src="https://github.com/user-attachments/assets/bf76e239-0334-41eb-9109-4a39223c36c4" />

Guardamos este token y es el que de ahora en adelante usaremos para ingresar. Algo interesante es que al ser un secret no se vera su valor en la UI de K8s.











