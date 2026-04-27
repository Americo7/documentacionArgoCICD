
# 📦 Instalación de Argo CD en Kubernetes

Esta guía describe paso a paso cómo instalar Argo CD en un clúster de Kubernetes desde cero, acceder a su interfaz web, y realizar el login inicial.

---

## 🧼 Paso 0: Limpieza previa (si aplica)

Si ya tenías Argo CD instalado anteriormente y deseas comenzar desde cero:

```bash
kubectl delete namespace argocd --wait
```

---

## 🏁 Paso 1: Crear el namespace `argocd`

```bash
kubectl create namespace argocd
```

---

## 🏗️ Paso 2: Instalar Argo CD con el manifiesto oficial

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Verifica que los pods se estén ejecutando:

```bash
kubectl get pods -n argocd
```
![alt text](/Images/image-25.png)
---

## 🖥️ Paso 3: Acceder a la interfaz web (UI)

### 🔧 Opción 1: Port Forward (modo local)

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Luego abre en tu navegador:

```
https://localhost:8080
```
![alt text](/Images/image-24.png)

> ⚠️ El navegador mostrará advertencia por certificado no válido (autofirmado). Puedes continuar.

---

## 🔐 Paso 4: Login inicial

### Usuario por defecto:

```
admin
```

### Obtener contraseña:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d && echo
```

---


## Instalar la CLI de Argo CD
Para Linux:

### Descargar la última versión estable
```bash
curl -SSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
```

### Hacerlo ejecutable
```bash
chmod +x argocd
``` 

### Moverlo a un directorio del PATH
```bash
sudo mv argocd /usr/local/bin/argocd
```

### Verificar instalación
```bash
argocd version
```



## 🔐 1. Agregar la clave pública (argo-gitops-key.pub) en GitLab como Deploy Key
🔁 Pasos en GitLab:
Ve a tu proyecto en GitLab:
👉 https://gitlab.agetic.gob.bo/ci-cd-pruebas/gitops-gestion-academica.git

En el menú izquierdo, haz clic en:
Settings → Repository → Deploy Keys

Clic en “Add deploy key”

Pega el contenido de tu archivo argo-gitops-key.pub:

![alt text](Images/image-45.png)

![alt text](Images/image-46.png)
💾 Luego:
Haz clic en el botón azul:
➡️ “Add key”


## Desde la interfaz de argoCD

✅ Cómo agregar un nuevo repositorio GitOps desde la interfaz web de Argo CD
Ingresa a la web
Abre: https://10.188.106.68
Inicia sesión con:

Usuario: admin

Contraseña: ARGOCDPASS

Haz clic en "Settings" (⚙️)
Lo encontrarás en la esquina superior derecha.

Selecciona "Repositories"

Haz clic en "+ Connect Repo using SSH" (o similar)
![alt text](Images/image-47.png)

🔐 2. SSH private key data
Abre una terminal y ejecuta:

```bash
cat ~/gitops/argo-cd/argo-gitops-key
```
Copia TODO el contenido, que se ve así:

vbnet
```
-----BEGIN OPENSSH PRIVATE KEY-----
aqui estara el codigo que te aparecera
-----END OPENSSH PRIVATE KEY-----
```
Pega eso exactamente en el campo SSH private key data en el navegador.


### Una vez teniendo la conexion de nuestro cluster con argoCD

*Aplicamos los manifiestos de nuestro repo GitOps en nuestro Cluster*

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: gestion-academica-preprod
  namespace: argocd
spec:
  destination:
    namespace: frontend
    server: https://kubernetes.default.svc
  source:
    repoURL: git@gitlab.agetic.gob.bo:ci-cd-pruebas/gitops-gestion-academica.git
    targetRevision: master  # o main, según la rama que usaste
    path: projects/gestion-academica
    helm:
      valueFiles:
        - values-preprod.yaml
  project: default
  syncPolicy:
    automated:
      selfHeal: true
      prune: true
```
*Posterios a aplicar los manifiestos se creara la Aplicacion en nuestro UI de Argo CD*
![alt text](Images/image44.png)

