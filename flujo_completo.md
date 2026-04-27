
# 📘 Documentación del Flujo CI/CD con Argo (Proyecto Junio 2025)

Este documento describe el flujo completo de integración y despliegue continuo (CI/CD) implementado en Kubernetes utilizando herramientas del ecosistema Argo: **Argo Workflows**, **Argo CD**, **Argo Events**, y **SealedSecrets**, junto con GitLab y Harbor.

---

## 🧰 Herramientas y Tecnologías Utilizadas

- **Argo Workflows**: Para la automatización de pipelines dentro del clúster.
- **Argo CD**: Para despliegue continuo basado en Git (GitOps).
- **Argo Events**: Para activar flujos automáticamente con eventos desde GitLab.
- **SealedSecrets**: Para el manejo seguro de variables sensibles.
- **Kaniko**: Para construir imágenes Docker sin requerir acceso a docker.sock.
- **Harbor**: Como registro de imágenes Docker privado.
- **GitLab**: Control de versiones y origen de eventos de automatización.
- **yq / skopeo / curl / git**: Utilitarios para manipular YAML, obtener digests, clonar repos y consultar APIs.

---

## 🔄 Flujo General del Pipeline CI/CD

![alt text](/Images/image-16.png)

### 1. Evento de Push desde GitLab (Argo Events)

![alt text](/Images/image-17.png)

- Se configura un `EventSource` tipo webhook.
- Se crea un `Sensor` que:
  - Escucha eventos tipo `push` desde GitLab.
  - Interpreta parámetros como `app_name`, `environment`, `git_repo_url`.
  - Lanza el `WorkflowTemplate` correspondiente con esos parámetros.

### 2. Clonación del Repositorio de la Aplicación

- Se ejecuta un paso `clone-repo`.
- Utiliza `bitnami/git` e inyecta la clave SSH montada desde el secreto `gitlab-ssh-key`.
- Se clona el repositorio dentro del volumen compartido `/workspace/source`.

### 3. Validación del Contexto de Build

- Se verifica que existan archivos clave como:
  - `Dockerfile`
  - `package.json` o `main.py`
  - `.env` si es necesario
- El pipeline se detiene si falta algún recurso esencial.

### 4. Generación del Archivo `.env` desde SealedSecrets

- Se monta un `SealedSecret` específico por entorno.
- Se accede al contenido en `/env-secret/variables`.
- Se genera un archivo `.env` dinámicamente desde ese contenido.
- El archivo se guarda junto al código fuente clonado.

### 5. Construcción de Imagen con Kaniko

- Se ejecuta Kaniko (`kaniko/executor`) en un contenedor sin daemon Docker.
- La imagen se construye desde el `Dockerfile` en `/workspace/source`.
- Se utiliza el `.env` generado para configuración.
- La imagen se sube a Harbor con nombre: `harbor-url/proyecto/app:tag`.

### 6. Obtención del Digest SHA256 de la Imagen

- Se usa `skopeo inspect` o la API de Harbor para obtener el digest SHA256.
- Este digest se almacena como output para los pasos posteriores.

### 7. Actualización del Repositorio GitOps

- Se clona el repositorio GitOps con la misma clave SSH.
- Se actualiza el archivo `values.yaml` o `values-<env>.yaml` usando `yq`:
```yaml
imagen_backend: putic.work.gd/proyecto/backend:<tag>@sha256:<digest>
```
- Se realiza commit y push automático.

### 8. Despliegue con Argo CD

- Argo CD detecta el cambio en Git.
- Sincroniza automáticamente el `Application` correspondiente.
- Aplica los cambios al clúster Kubernetes según el entorno (`preprod`, `prod`).

---

## 🔐 Manejo Seguro de Secretos (SealedSecrets)

- Se generan `SealedSecrets` usando `kubeseal` y la clave pública del controlador.
- Se crean secretos por entorno: `frontend-env-variables-preprod`, etc.
- Se montan en workflows como volúmenes y se usan para crear `.env` en tiempo de ejecución.
- Se probó la desencriptación en otro clúster con la clave exportada del controlador original.

---

## 🧱 Separación por Entorno y Componentes

- Cada pipeline está separado por componente:
  - `frontend-pipeline`
  - `backend-pipeline`
  - `correspondencia-pipeline`
- Se utilizan parámetros dinámicos para:
  - `app_name`
  - `environment`
  - `git_repo_url`
  - `docker_image_name`
- Se mantiene una estructura GitOps por entorno (`values-preprod.yaml`, `values-prod.yaml`, etc).

---

## ✅ Resultado

El flujo implementado permite:

- Automatizar desde el push de código hasta el despliegue final.
- Controlar versiones por digest (`sha256`) para mayor trazabilidad.
- Asegurar el uso seguro de secretos.
- Mantener un control total del estado del clúster desde Git.


