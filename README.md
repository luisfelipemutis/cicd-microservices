# CI/CD Microservices — Proyecto de estudio

Proyecto práctico para aprender los conceptos fundamentales de **microservicios**, **contenedores Docker**, **CI/CD**, **Kubernetes** y **Azure Kubernetes Service (AKS)**.

Fue creado como una práctica educativa para comprender cómo se construye, empaqueta y despliega una aplicación formada por varios servicios. El proyecto no busca ofrecer una aplicación de producción: demuestra de forma sencilla el flujo completo desde el código hasta un entorno desplegado en Kubernetes.

## ¿Qué hace el proyecto?

El proyecto contiene dos servicios independientes:

- **API:** aplicación web creada con Python y Flask.
- **Worker:** proceso de Python que ejecuta tareas simuladas de forma continua.

La API muestra una página informativa con los integrantes del proyecto, las tecnologías utilizadas, el objetivo de la práctica y datos básicos del servidor. También ofrece un endpoint de estado que permite comprobar si el servicio está funcionando.

El worker representa un proceso secundario o trabajo en segundo plano. Cada 30 segundos imprime un mensaje indicando que ha procesado una tarea simulada. No modifica ni consulta la API ni utiliza una base de datos o cola de mensajes.

## ¿Para qué sirve?

Este proyecto sirve como laboratorio para practicar:

- Desarrollo de una aplicación web con Flask.
- Separación de responsabilidades mediante microservicios.
- Creación de imágenes Docker.
- Ejecución de servicios en contenedores.
- Despliegue de aplicaciones en Kubernetes.
- Uso de réplicas y servicios de balanceo de carga.
- Configuración de liveness y readiness probes.
- Uso de Azure Container Registry como repositorio de imágenes.
- Despliegue de servicios en Azure Kubernetes Service.
- Comprensión de un flujo CI/CD automatizado.

## Tecnologías utilizadas

- **Python 3.9:** lenguaje utilizado por la API y el worker.
- **Flask:** framework para construir la API web.
- **Docker:** empaqueta cada servicio como una imagen independiente.
- **Dockerfile:** instrucciones utilizadas para construir las imágenes.
- **Kubernetes:** plataforma de orquestación de contenedores.
- **Azure Kubernetes Service:** distribución administrada de Kubernetes en Azure.
- **Azure Container Registry:** repositorio para almacenar las imágenes Docker.
- **GitHub Actions:** herramienta prevista para automatizar CI/CD, aunque los workflows no están incluidos en este proyecto.
- **Terraform:** herramienta prevista para crear la infraestructura, aunque no hay archivos de Terraform en el repositorio actual.

## Arquitectura general

```text
GitHub
  |
  | Código fuente
  v
Docker
  |
  +--> Imagen de la API ---> Azure Container Registry
  |
  +--> Imagen del Worker -> Azure Container Registry
                                  |
                                  v
                         Azure Kubernetes Service
                                  |
                          +-------+-------+
                          |               |
                     API (2 pods)   Worker (1 pod)
                          |
                          v
                    LoadBalancer
                          |
                          v
                     Navegador web
```

La API se despliega con dos réplicas para demostrar tolerancia y balanceo de carga dentro de Kubernetes. El worker se despliega con una sola réplica.

## Contenido del proyecto

```text
.
├── api/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── worker/
│   ├── worker.py
│   └── Dockerfile
├── manifests/
│   ├── api-deployment.yaml
│   └── worker-deployment.yaml
└── README.md
```

### `api/app.py`

Contiene la aplicación Flask.

Rutas disponibles:

- `/`: muestra la página principal con la descripción de la práctica, las tecnologías, el equipo y la información del servidor.
- `/health`: devuelve el estado de la API en formato JSON.

Ejemplo de respuesta de `/health`:

```json
{
  "status": "healthy",
  "service": "api",
  "version": "3.0.0",
  "timestamp": "2026-01-01T12:30:00"
}
```

La aplicación usa el puerto `5000` y se ejecuta escuchando en todas las interfaces de red.

### `api/requirements.txt`

Declara las dependencias necesarias:

- `Flask==2.3.3`
- `kubernetes==28.1.0`

La dependencia de Kubernetes está instalada, aunque la aplicación actual no utiliza su SDK. Puede representar una preparación para futuras funcionalidades, como consultar recursos del clúster desde la API.

### `api/Dockerfile`

Construye la imagen de la API:

1. Parte de una imagen base de Python 3.9.
2. Instala las herramientas necesarias para instalar dependencias.
3. Copia `requirements.txt` e instala las dependencias.
4. Copia el código de la aplicación.
5. Expone el puerto `5000`.
6. Inicia el proceso mediante `python app.py`.

### `worker/worker.py`

Contiene un proceso infinito que:

1. Informa que el worker inició.
2. Lee el nombre del pod o del contenedor mediante la variable `HOSTNAME`.
3. Incrementa un contador.
4. Imprime una tarea simulada.
5. Espera 30 segundos.
6. Repite el proceso indefinidamente.

El worker no se comunica con la API y no tiene endpoints HTTP. Su función es ilustrar un segundo contenedor que se ejecuta como parte del sistema.

### `worker/Dockerfile`

Construye la imagen del worker a partir de Python 3.9, copia `worker.py` y ejecuta el script.

### `manifests/api-deployment.yaml`

Contiene dos recursos de Kubernetes:

- Un **Deployment** para la API.
- Un **Service** de tipo `LoadBalancer` para exponerla.

El Deployment configura:

- Dos réplicas de la API.
- La imagen `IMAGE_PLACEHOLDER_API`, que debe reemplazarse por una imagen real.
- El puerto de contenedor `5000`.
- Una liveness probe en `/health` cada 10 segundos.
- Una readiness probe en `/health` cada 5 segundos.
- La cuenta de servicio `api-service-account`.
- El secreto `acr-pull-secret` para descargar la imagen desde ACR.

El Service expone la API en el puerto `80` y redirige el tráfico al puerto `5000` de los contenedores.

### `manifests/worker-deployment.yaml`

Contiene un Deployment que:

- Crea una réplica del worker.
- Usa la imagen `IMAGE_PLACEHOLDER_WORKER`, que debe reemplazarse.
- Usa `acr-pull-secret` para descargar la imagen desde ACR.

El worker no expone puertos porque no ofrece servicios HTTP.

## Ejecución local de la API

### Requisitos

- Python 3.9 o compatible.
- `pip`.
- Opcionalmente, Docker.

### Ejecución con Python

Desde la raíz del proyecto:

```bash
cd api
pip install -r requirements.txt
python app.py
```

Abre en el navegador:

```text
http://localhost:5000
```

Comprueba el endpoint de salud:

```text
http://localhost:5000/health
```

Para detener el proceso usa `Ctrl+C`.

### Ejecución de la API con Docker

Desde la carpeta `api`:

```bash
docker build -t cicd-api:local .
docker run --rm -p 5000:5000 cicd-api:local
```

Después abre:

```text
http://localhost:5000
```

### Ejecución del worker con Python

Desde la raíz del proyecto:

```bash
cd worker
python worker.py
```

El proceso permanecerá ejecutándose y mostrará un nuevo mensaje cada 30 segundos. Deténlo con `Ctrl+C`.

### Ejecución del worker con Docker

Desde la carpeta `worker`:

```bash
docker build -t cicd-worker:local .
docker run --rm cicd-worker:local
```

## Ejecutar ambos servicios con Docker

El repositorio no incluye un archivo `docker-compose.yml`, por lo que ambos servicios deben construirse y ejecutarse por separado.

Desde la raíz del proyecto:

```bash
# Construir y ejecutar la API
docker build -t cicd-api:local ./api
docker run --name api-local -d -p 5000:5000 cicd-api:local

# Construir y ejecutar el worker
docker build -t cicd-worker:local ./worker
docker run --name worker-local --rm cicd-worker:local
```

Para detener la API:

```bash
docker stop api-local
docker rm api-local
```

Para detener el worker, usa `Ctrl+C` o detén su contenedor desde Docker.

## Preparar las imágenes para Kubernetes

Antes de aplicar los manifiestos, reemplaza los marcadores de las imágenes:

```text
IMAGE_PLACEHOLDER_API
IMAGE_PLACEHOLDER_WORKER
```

Por ejemplo, si las imágenes están en Azure Container Registry:

```text
<nombre-registro>.azurecr.io/cicd-api:v1
<nombre-registro>.azurecr.io/cicd-worker:v1
```

Cada manifiesto debe contener la ruta completa de la imagen correspondiente.

## Requisitos para Kubernetes

Para desplegar el proyecto necesitas:

- Un clúster de Kubernetes o AKS.
- `kubectl` configurado para el clúster.
- Permisos para crear Deployments y Services.
- Imágenes almacenadas en un registro accesible.
- Un secreto llamado `acr-pull-secret`.
- Una service account llamada `api-service-account`.
- Un proveedor de Kubernetes compatible con Services de tipo `LoadBalancer`.

Ejemplo conceptual de aplicación de los manifiestos:

```bash
kubectl apply -f manifests/api-deployment.yaml
kubectl apply -f manifests/worker-deployment.yaml
```

Para comprobar los recursos:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

Para obtener la dirección pública asignada a la API:

```bash
kubectl get service api-service
```

Cuando el proveedor asigna una IP externa, la API puede consultarse en:

```text
http://<ip-externa>/
http://<ip-externa>/health
```

## Cómo se relaciona con CI/CD

El objetivo de la práctica es sentar las bases de un flujo CI/CD:

1. Un desarrollador modifica el código.
2. Git almacena y versiona el cambio.
3. GitHub Actions puede construir las imágenes Docker.
4. Las imágenes pueden etiquetarse con una versión.
5. Las imágenes se publican en Azure Container Registry.
6. Kubernetes descarga las nuevas imágenes.
7. Los manifiestos despliegan o actualizan los servicios.

Este repositorio contiene los componentes necesarios para la aplicación y el despliegue, pero no contiene todavía:

- Workflows de GitHub Actions.
- Archivos de Terraform.
- Pipelines completos de CI/CD.
- Estrategia de pruebas automatizadas.
- Archivos Docker Compose.
- Scripts para crear automáticamente el clúster o el registro.

Por tanto, puede considerarse una base de estudio que se puede ampliar con automatización.

## Conceptos que puede servir para explicar

- **Microservicio:** componente pequeño con una responsabilidad definida.
- **Contenedor:** unidad que incluye la aplicación y sus dependencias.
- **Imagen:** plantilla utilizada para crear contenedores.
- **Deployment:** recurso que indica a Kubernetes cómo ejecutar y mantener aplicaciones.
- **Pod:** unidad mínima de ejecución de Kubernetes que contiene uno o más contenedores.
- **Replica:** copia adicional de un servicio para distribuir carga o mantener disponibilidad.
- **Service:** recurso que proporciona una forma estable de acceder a pods.
- **LoadBalancer:** exposición de un servicio mediante una dirección pública gestionada por el proveedor.
- **Liveness probe:** comprobación que permite saber si un contenedor continúa funcionando.
- **Readiness probe:** comprobación que determina si un contenedor está preparado para recibir tráfico.
- **ACR:** Azure Container Registry, repositorio privado de imágenes.
- **AKS:** servicio administrado de Kubernetes en Azure.
- **CI:** integración continua; automatiza validaciones y construcción de software.
- **CD:** despliegue continuo; automatiza la entrega de cambios a un entorno.

## Limitaciones actuales

- No existe persistencia de datos.
- Los servicios no intercambian mensajes ni comparten una cola.
- El worker realiza tareas simuladas, no tareas reales.
- La API no tiene autenticación ni autorización.
- La versión está escrita directamente en el código.
- Los marcadores de imágenes deben modificarse manualmente.
- El repositorio no incluye la infraestructura ni la automatización CI/CD completa.
- La aplicación no incluye pruebas unitarias o de integración.

Estas limitaciones son apropiadas para un proyecto de aprendizaje y pueden resolverse como ejercicios adicionales.

## Posibles mejoras para practicar

- Agregar GitHub Actions para construir y publicar las imágenes automáticamente.
- Añadir Terraform para crear ACR y AKS.
- Definir pruebas automatizadas antes de construir las imágenes.
- Usar etiquetas de versión gestionadas desde el pipeline.
- Crear un archivo Docker Compose para desarrollo local.
- Añadir comunicación real entre API y worker mediante Redis o RabbitMQ.
- Incorporar una base de datos.
- Añadir métricas y logs centralizados.
- Implementar secretos de Kubernetes sin información sensible en los manifiestos.
- Configurar límites de CPU y memoria.
- Agregar autoscaling mediante HPA.
- Crear entornos separados para desarrollo, pruebas y producción.

## Resumen

Este proyecto utiliza dos servicios Python sencillos para mostrar cómo funciona un sistema contenedorizado y desplegado en Kubernetes.

La **API** proporciona una interfaz web y un endpoint de salud. El **worker** demuestra un proceso continuo que puede ejecutar tareas en segundo plano. Los **Dockerfiles** permiten empaquetar los servicios y los **manifiestos YAML** describen cómo ejecutarlos en Kubernetes con réplicas, probes, servicios y acceso a imágenes privadas.

En conjunto, representa una base práctica para estudiar la relación entre desarrollo, contenedores, orquestación y automatización CI/CD.

Se deshabilita CI/CD en git hub.