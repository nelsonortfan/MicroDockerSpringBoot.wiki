- [Instalación y Configuración Kubernetes usando Docker Desktop](#Instalación-y-Configuración-Kubernetes-usando-Docker-Desktop)
- [Instalación Helm](#Instalación-Helm)
- [Configuración UI de K8s](#Configuración-UI-de-K8s)
- [Despliegue de los Microservicios](#Despliegue-de-los-Microservicios)
- [Self Healing Automático](#Self-Healing-Automático)
- [Rollout y Rollback](#Rollout-y-Rollback)
- [Eliminar Services Deployments y Pods](#Eliminar-Services-Deployments-y-Pods)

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

# Despliegue de los Microservicios

Antes de realizar la configuración y despliegue de los microservicios revisamos los deployments existentes, en este caso solo veremos que tenemos 1 por default:

<img width="902" height="400" alt="validacion 1" src="https://github.com/user-attachments/assets/7f460137-1b16-413e-8315-c131bfed33e6" />

Creamos el siguiente archivo .yml para configurar el deployment y el service para el servicio de configserver:

<img width="681" height="600" alt="configserver archivo yml 1B" src="https://github.com/user-attachments/assets/f495ef41-c149-4832-a04a-d3e1ea1e68d7" />

Procedemos a hacer el despliegue de este archivo y vemos el deployment, el replicaset y el service:

<img width="1317" height="600" alt="despliegue y validacion post 2" src="https://github.com/user-attachments/assets/c8a213ad-22c1-4d55-932d-0337aad1b754" />

Vemos el despliegue en la UI de K8s:

<img width="1500" height="600" alt="deployment en UI 3" src="https://github.com/user-attachments/assets/69e2f832-f12e-4b25-b780-9b784ac65212" />

Vemos también el Pod en la UI:

<img width="1500" height="600" alt="Pod en UI 4" src="https://github.com/user-attachments/assets/d0ae5269-162c-41d2-a616-0d398cd4bd1e" />

Hacemos click en el pod y vemos los logs:

<img width="1500" height="600" alt="pod los 5" src="https://github.com/user-attachments/assets/f5132216-599d-471e-ba72-abe41e02cc00" />

<img width="1500" height="600" alt="pod logs UI 6" src="https://github.com/user-attachments/assets/c96b51fa-2304-4ae0-a5fe-f6a0a79644fd" />

Validamos que el despliegue este funcionando accediendo a la url de ConfigServer para ver las propiedades de Accounts y el ambiente PRD:

<img width="1500" height="600" alt="validar servicio desplegado url 7" src="https://github.com/user-attachments/assets/c3941547-034b-4de2-93ff-b74848300f0b" />

Para poder desplegar valores que se usan en variables en varios archivos, construimos un archivo configmap:

<img width="1500" height="600" alt="archivo configmap 8" src="https://github.com/user-attachments/assets/4351dd84-99df-4ef2-ad9e-e047779567be" />

Lo desplegamos y lo vemos en la UI de K8s:

<img width="1272" height="247" alt="despliegue configmap 9" src="https://github.com/user-attachments/assets/576d5436-44bc-4ded-85db-818d60777077" />

<img width="1500" height="600" alt="configmap en UI 10" src="https://github.com/user-attachments/assets/0f85c848-25bf-4184-ba55-0ac5800d7acd" />

<img width="1500" height="600" alt="configmap UI detalles 11" src="https://github.com/user-attachments/assets/fc38dd20-0cb2-4d35-8788-bb2815345d32" />

Creamos el resto de los archivos que estarán en el repositorio y el orden en que deben ser desplegados:

<img width="1500" height="600" alt="servicios a desplegar en orden 12" src="https://github.com/user-attachments/assets/6606ebc7-b20a-409b-ac20-625555759ab9" />

Creamos el contenido del archivo de Keycloak y lo desplegamos:

<img width="500" height="800" alt="servicio keycloack 13" src="https://github.com/user-attachments/assets/87a4322e-623a-4bac-8fc6-932ead925de0" />

<img width="1292" height="265" alt="Despliegue Keycloack 14" src="https://github.com/user-attachments/assets/950a29c1-111b-4c8d-861b-5d5eae47a8cb" />

Vemos en los logs de UI de K8s que haya iniciado:

<img width="1500" height="600" alt="keycloack K8s UI deployment 15" src="https://github.com/user-attachments/assets/c8730331-40de-410e-a723-f49c535da8d7" />

Hacemos lo mismo para Eureka:

<img width="500" height="800" alt="eureka archivo 16" src="https://github.com/user-attachments/assets/679052bd-0922-4040-a12d-366d220a4ce5" />

<img width="1326" height="265" alt="despliegue eureka 17" src="https://github.com/user-attachments/assets/92b51dae-1888-43a8-8cf1-64c104f556d3" />

<br/>

<img width="1500" height="600" alt="Logs Eureka K8s UI 18" src="https://github.com/user-attachments/assets/d7b63e30-c583-4c72-b21e-c544c62a3e8e" />

Validamos que Eureka este funcionando:

<img width="1500" height="600" alt="Eureka Server run 19" src="https://github.com/user-attachments/assets/c501e2ed-f40a-4ee7-9e93-528b77567504" />

Ahora hacemos lo mismo con el servicio Accounts:

<img width="500" height="600" alt="Accounts archivo 20" src="https://github.com/user-attachments/assets/8fe4c595-bc6a-4dc3-84c5-14e5534658a6" />

<img width="1277" height="287" alt="despliegue Accounts 21" src="https://github.com/user-attachments/assets/beae9afe-2b01-4a90-bb70-d05602c7be31" />

<img width="1500" height="600" alt="logs accounts K8s UI 22" src="https://github.com/user-attachments/assets/d47ea3a0-b297-4112-b85c-ae69b3087883" />

Vemos que se comunica en Eureka:

<img width="1500" height="600" alt="eureka con accounts 23" src="https://github.com/user-attachments/assets/e2e05b37-6460-4fec-aa1f-499c74ce607d" />

Ahora configuramos los archivos de Cards y Loans y los desplegamos:

<img width="500" height="700" alt="archivo loans 24" src="https://github.com/user-attachments/assets/db98f300-9d09-45b5-b198-6ea284337baf" />

<img width="500" height="700" alt="archivo cards 25" src="https://github.com/user-attachments/assets/da809540-f209-40ce-ba70-4843fb81cf7d" />

<img width="1252" height="327" alt="Despliegue cards y loans 27" src="https://github.com/user-attachments/assets/35f73d33-1b5f-4117-95a4-aa2f41a418b7" />

Vemos los logs de Cards y Loans en UI de K8s:

<img width="1500" height="700" alt="logs cards 27" src="https://github.com/user-attachments/assets/3f1e8c56-28ee-480e-86a6-6a62a3fcd248" />

<img width="1500" height="700" alt="logs loan 28" src="https://github.com/user-attachments/assets/16671f95-6dfe-491e-bf9b-6a7f81cdd619" />

Vemos que se vean reflejados en Eureka Server:

<img width="1500" height="700" alt="eureka 29" src="https://github.com/user-attachments/assets/60556028-ca24-4ec8-bd06-0f69399fc605" />

Ahora configuramos el archivo para el servicio Gateway server, desplegamos y vemos los logs:

<img width="500" height="700" alt="gateway archivo 30" src="https://github.com/user-attachments/assets/f5e7b9a2-bd5e-4571-bc80-1597e612ba8e" />

<img width="1266" height="225" alt="despliegue gateway 31" src="https://github.com/user-attachments/assets/4b622cf5-a355-41d0-a251-2a4076798b8c" />

<img width="1500" height="700" alt="logs gatewayserver k8s UI 32" src="https://github.com/user-attachments/assets/4e2db550-84ea-4e9c-a2b5-4253b4bfe2ee" />

Finalmente podemos ver todos los pods hechos en la UI de K8s:

<img width="1500" height="700" alt="pods K8 33" src="https://github.com/user-attachments/assets/b90639bb-64b3-4abe-b5c9-b346f63db275" />

Y también los deployments:

<img width="1500" height="700" alt="deployments UI K8s 34" src="https://github.com/user-attachments/assets/a978af6e-0504-422f-b282-8b31a0dbef4d" />

Al igual que los replicaset y los services:

<img width="1500" height="700" alt="replicaset UI K8s 35" src="https://github.com/user-attachments/assets/be5a52c5-44e1-4cdb-8b13-1b6c96835f6f" />

<img width="1500" height="700" alt="services Ui K8s 36" src="https://github.com/user-attachments/assets/76dd9f53-527e-4c60-a48e-85ae02711b39" />

Desde la ventana de comandos veremos todos los recursos que tenemos en K8s:

<img width="1500" height="700" alt="Resumen kubectl comando 37" src="https://github.com/user-attachments/assets/3a5e1ab7-f756-492a-9a21-277fcadd936a" />

Configuramos Keycloak y hacemos los tests desde Postman donde vemos que son satisfactorios:

<img width="1500" height="700" alt="Postman test 37" src="https://github.com/user-attachments/assets/dc77036d-406c-4d0e-8e33-efc8c26ddb91" />

<img width="1500" height="700" alt="Postman test 38 OK" src="https://github.com/user-attachments/assets/2d9520d8-c2b4-4bd5-89f6-06caea551b5c" />

# Self Healing Automático

En el archivo de despliegue del Microservicio Accounts, cambiamos el numero de replicas a 2:

<img width="675" height="941" alt="accounts replicas 2 39" src="https://github.com/user-attachments/assets/c46479b0-ed1c-4f33-a687-ed86fb2330ef" />

Aplicamos los cambios hacia Kubernetes y vemos que se crea automaticamente el otro Pod. Procedemos a eliminarlo y vemos que automaticamente se crea otro dada la configuracion:

<img width="1586" height="700" alt="automatic self healing 40" src="https://github.com/user-attachments/assets/d2d621b8-9c81-47b7-a513-f27970a42129" />

Si queremos ver los detalles, ejecutamos el **comando** `kubectl get events --sort-by=.metadata.creationTimestamp` para ver los eventos y lo organizamos por fecha:

<img width="1918" height="700" alt="eventos self healing parte 1 41" src="https://github.com/user-attachments/assets/d3df8c6d-ad0b-4d11-8d0a-ce26b85a0540" />

<img width="1918" height="700" alt="eventos self healing parte 2 42" src="https://github.com/user-attachments/assets/5e4d6a14-ae11-417d-84be-b5de90fd3aa7" />

Tambien podemos configurar el numero de replicas por comando como se muestra a continuacion:

`kubectl scale deployment accounts-deployment --replicas=1`

<img width="1613" height="423" alt="dejando un replicaset a 1 por comando 43" src="https://github.com/user-attachments/assets/875248f4-af45-4980-910e-7125d8439144" />

y con el comando para describir un Pod mediante su nombre, encontramos la configuracion del mismo:

`kubectl describe pod nombre_pod`

<img width="1918" height="700" alt="comando para ver descripcion de pod 44" src="https://github.com/user-attachments/assets/ba86d940-71c3-4497-9783-7d014b85315c" />

<img width="1918" height="700" alt="comando para ver descripcion de pod 45" src="https://github.com/user-attachments/assets/356b895a-a89d-4239-b7dc-c5f119f70d4b" />

# Rollout y Rollback

Por medio de comandos, le podemos decir que tambien queremos desplegar otra versión de la imagen de nuestro microservicio gatewayserver, como por ejemplo la S11. En caso de que no se encuentre la imagen, se vera error al traer de traerla cuando veamos los pods:

<img width="1918" height="732" alt="error con imagen no existente" src="https://github.com/user-attachments/assets/2dd160e0-3e67-4857-b1dc-b3e91079b9fe" />

Para ver los rollouts hechos ejecutamos el **comando** para ver las revisiones y podemos hacer el rollback mediante comando para devolvernos a la que necesitemos:

`kubectl set image deployment gatewayserver-deployment gatewayserver=nelork/gatewayserver:s11 --record`

`kubectl rollout history deployment gatewayserver-deployment`

`kubectl rollout undo deployment gatewayserver-deployment --to-revision=1`

<img width="1767" height="361" alt="rollout comando 47" src="https://github.com/user-attachments/assets/9232005e-77a6-47b3-9d13-41a9ec8fc1cc" />

# Eliminar Services Deployments y Pods

Una vez terminado nuestros microservicios y no se necesiten más, podemos eliminar todo lo que hemos desplegado a Kubernetes para liberar recursos. Empezamos eliminando los servicios:

<img width="1312" height="700" alt="eliminar servicio 48" src="https://github.com/user-attachments/assets/74a8c411-12e7-4603-9f7a-fe8a663ce56d" />

Luego podemos eliminar un deployment como el de cards, donde se evidencia que al hacer esto se elimina directamente el Pod:

<img width="1423" height="626" alt="eliminar deployment 49" src="https://github.com/user-attachments/assets/a0580a55-f511-4d33-81db-9df77706059d" />

Procedemos a eliminar todos los deployments por **comando**: `kubectl delete deployment --all`

<img width="1320" height="465" alt="eliminar todos los deploys pods y replicaset 50" src="https://github.com/user-attachments/assets/9c019c04-d50c-4fc1-b1e7-3a008f5671b3" />

Algo similar con los servicios por **comando** `kubectl delete services --all`:

<img width="1297" height="666" alt="eliminar todos los servicios 51" src="https://github.com/user-attachments/assets/f3f37fe6-626a-4a32-b188-77726bac6891" />

Se evidencia que el unico servicio no eliminado es el que trae Kubernetes por default.

En conclusión, al eliminar un service el deployment y el pod siguen existiendo. Al eliminar un deployment se elimina tambien el Pod que ha creado para manejar el contenedor que tendra en su interior.

