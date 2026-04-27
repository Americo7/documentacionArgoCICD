
## PARTE 1: Instalar Sealed Secrets
1.1. Instalar el controlador en el clúster Kubernetes
instala con Helm (100% confiable)
Helm te garantiza una instalación completa y actualizada del Sealed Secrets Controller.

## Paso 1: Añade el repositorio de Bitnami
```
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

## Paso 2: Instala Sealed Secrets en el namespace sealed-secrets
```
helm install sealed-secrets bitnami/sealed-secrets --namespace sealed-secrets --create-namespace
```


## Verifica que el pod se cree correctamente:
```
kubectl get pods -n sealed-secrets
```

## instalar kubeseal

### Puedes comprobar la última versión aquí.

```
KUBESEAL_VERSION='0.27.3'

curl -OL "https://github.com/bitnami-labs/sealed-secrets/releases/download/v${KUBESEAL_VERSION:?}/kubeseal-${KUBESEAL_VERSION:?}-linux-amd64.tar.gz"

tar -xvzf kubeseal-${KUBESEAL_VERSION:?}-linux-amd64.tar.gz kubeseal

sudo install -m 755 kubeseal /usr/local/bin/kubeseal

rm kubeseal-${KUBESEAL_VERSION:?}-linux-amd64.tar.gz
```

### Una vez completada la instalación, ejecute el siguiente comando para comprobar que está instalado.

```
kubeseal --version
```

# 🧾 1. Crea el archivo frontend-env-secret.yaml
En tu directorio ~/k8s_f/frontend/argo-cd/workflows/, crea este archivo con:


```
nano frontend-env-secret.yaml
```
Pega lo siguiente

yaml

````
kind: Secret
metadata:
  name: frontend-env-variables
  namespace: argo
type: Opaque
stringData:
  NEXT_PUBLIC_APP_ENV: "production"
  NEXT_PUBLIC_SITE_NAME: "YATIC"
  NEXT_PUBLIC_PATH: ""
  NEXT_PUBLIC_BASE_URL: "https://yatic-back.preprod.agetic.gob.bo/api"
  NEXT_PUBLIC_CIUDADANIA_URL: "https://portal.ciudadania.demo.agetic.gob.bo/"
  NEXT_PUBLIC_FIRMADOR_URL: "https://localhost:4637"
  NEXT_PUBLIC_FILE_SIZE_MAX: "2"
  NEXT_PUBLIC_MOSPARO_HOST: "https://mosparo.example.com"
  NEXT_PUBLIC_MOSPARO_UUID: "example-uuid"
  NEXT_PUBLIC_MOSPARO_PUBLICKEY: "example-public-key"
````



## 🔐 2. Sella el secreto
Ejecuta:
```
kubeseal --format=yaml \
  --controller-namespace sealed-secrets \
  --controller-name sealed-secrets \
  < frontend-env-secret.yaml \
  > sealed-frontend-env-secret.yaml
```

Esto genera un archivo seguro: sealed-frontend-env-secret.yaml

## 🚀 3. Aplica el SealedSecret en tu clúster
```
kubectl apply -f sealed-frontend-env-secret.yaml -n argo
```

## ✅ 4. Verifica que el Secret fue creado correctamente
```
kubectl get secret frontend-env-variables -n argo
```

Deberías ver algo como:

```
NAME                     TYPE     DATA   AGE
frontend-env-variables   Opaque   10     5s
```


✅ Ver todos los SealedSecrets:
```bash
kubectl get sealedsecrets -A
```
*-A muestra todos los namespaces.*


*Puedes filtrar por namespace si lo deseas, por ejemplo: argo*

```bash
kubectl get sealedsecrets -n argo
```

## primero creamos el archivo donde estaran las variables de entorno

```bash
nano sealed-secret-preprod.yaml
```
*Con el siguiente contenido*

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: frontend-env-variables-preprod
  namespace: argo
type: Opaque
stringData:
  NEXT_PUBLIC_APP_ENV: production
  NEXT_PUBLIC_SITE_NAME: YATIC
  NEXT_PUBLIC_PATH: 
  NEXT_PUBLIC_BASE_URL: https://yatic-back.preprod.agetic.gob.bo/api
  NEXT_PUBLIC_CIUDADANIA_URL: https://portal.ciudadania.demo.agetic.gob.bo/
  NEXT_PUBLIC_FIRMADOR_URL: https://localhost:4637
  NEXT_PUBLIC_FILE_SIZE_MAX: 2
  NEXT_PUBLIC_MOSPARO_HOST: 
  NEXT_PUBLIC_MOSPARO_UUID: 
  NEXT_PUBLIC_MOSPARO_PUBLICKEY: 
```

---
# ✨ Migración de SealedSecrets entre clústeres Kubernetes (Paso a Paso)

Este documento describe cómo reutilizar los mismos **SealedSecrets** en un segundo clúster Kubernetes replicando la **clave privada TLS** del controlador de `sealed-secrets`.

---

## ⚖️ Requisitos previos

* Tener **dos clústeres Kubernetes**:

  * `cluster_americo`: clúster original donde ya funciona SealedSecrets.
  * `test`: nuevo clúster donde deseamos reutilizar los mismos SealedSecrets.

* Tener `kubectl` configurado para acceder a ambos clústeres.

* Tener instalado el **controlador de sealed-secrets** en ambos clústeres (`kubeseal` también si quieres sellar desde CLI).

---

## ✅ Paso 1: Detectar la clave privada TLS en el clúster original

1. Cambiar al contexto original:

   ```bash
   kubectl config use-context default
   ```

2. Listar los secretos:

   ```bash
   kubectl get secrets -n sealed-secrets
   ```

3. Buscar uno con nombre similar a:

   ```
   sealed-secrets-key2nv8p
   ```
  ![alt text](/Images/image-18.png)
---

## ✅ Paso 2: Exportar la clave privada TLS

Desde el clúster `cluster_americo`:

```bash
kubectl get secret sealed-secrets-keyXXXXX -n sealed-secrets -o yaml > sealed-secrets-key.yaml
```

> ⚠️ Este archivo es **altamente sensible**. Cualquier clúster que lo tenga podrá desencriptar tus `SealedSecrets`.


Creara un archivo *sealed-secrets-key.yaml*

![alt text](/Images/image-19.png)

Copiamos el contenido de ese archivo 
---

## ✅ Paso 3: Transferir el archivo al segundo clúster

En el segundo cluster creamos el archivo *sealed-secrets-key.yaml*:

```bash
nano sealed-secrets-key.yaml
```
Y copiamos el contenido que teniamos en nuestro cluster original a este nuevo

---

## ✅ Paso 4: Aplicar la clave TLS en el segundo clúster

1. Cambiar el contexto al nuevo clúster:

   ```bash
   kubectl config use-context test
   ```

2. Aplicar la clave:

   ```bash
   kubectl apply -f ~/k8s/selead_secret/sealed-secrets-key.yaml -n sealed-secrets
   ```

---

## ✅ Paso 5: Reiniciar el controlador

```bash
kubectl rollout restart deployment sealed-secrets -n sealed-secrets
```

Verifica que el pod vuelva a estar en `Running`:

```bash
kubectl get pods -n sealed-secrets
```



---

## ✅ Paso 6: Aplicar un SealedSecret existente

1. Crear el namespace (si es necesario):

   ```bash
   kubectl create namespace argo
   ```

2. Copiamos el archivo de cualquier sealedSecret que tengamos en el original al     nuevo
Ejemplo el secreto *sealed-frontend-env-secret-prod.yaml*
   ```bash
   nano sealed-frontend-env-secret-prod.yaml 
   ``` 
```yaml 
  ---
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  creationTimestamp: null
  name: frontend-env-variables-prod
  namespace: argo
spec:
  encryptedData:
    NEXT_PUBLIC_APP_ENV: AgAbhCzRZfThzU35rHFsWD8vKyNG1p0Hi5uKCWmF4sDtdb11qagsxX3Q1YmEbkt9aQqw/c8TFqmLsfjropiO6xogfeNWoG1PkC2k2mmZ9mUYy5Qik6YW/XXfgNLGLR79pxkl0DFnfifKvyPXq3EdcG17n+Fqs4g7a6+rFoqEBgThe6kAkwx6n1qkQjWFo7zaMebcRdIdDzakcZDF3szTGOA7rUr7GTP9YLwWGDv00vsnCgWtsJKfrjOCqqfaGCWecOMjM2FizC2zOaJstf4INymAs1jBMS1fBTGCUQMPXAn6Ka5hS3Cz2gR5GK1S8t5p9t
  template:
    metadata:
      annotations:
        sealedsecrets.bitnami.com/managed: "true"
      creationTimestamp: null
      name: frontend-env-variables-prod
      namespace: argo
    type: Opaque
  ```

3. Aplicar el SealedSecret:

   ```bash
   kubectl apply -f sealed-frontend-env-secret-prod.yaml -n argo
   ```

4. Verificar que se desencripta:

   ```bash
   kubectl get secrets -n argo
   ```

---

## ✅ Paso 7: Visualizar el secreto desencriptado

```bash
kubectl get secret frontend-env-variables-prod -n argo -o json | jq -r '.data | to_entries[] | "\(.key): \(.value | @base64d)"'
```

---

## ⚠️ Seguridad

* El archivo `sealed-secrets-key.yaml` contiene la **clave privada del controlador**, no del clúster.
* Eliminarlo una vez usado:

  ```bash
  rm sealed-secrets-key.yaml
  ```

---

## 🔄 Regenerar claves

Si eliminas el `sealed-secrets-key` del clúster, el controlador generará una nueva automáticamente en su próxima ejecución (y los SealedSecrets antiguos **no funcionarán**).
