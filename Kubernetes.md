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
