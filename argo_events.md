# INSTALACION Y CONFIGURACION DE ARGO EVENTS PARA CAPTAR LOS WEBHOOKS 

## Paso 1. Crear el namespace argo-events
```
kubectl create namespace argo-events
```
## Paso 2. Instalar todos los componentes oficiales de Argo Events
```
kubectl apply -n argo-events -f https://raw.githubusercontent.com/argoproj/argo-events/stable/manifests/install.yaml
```
Esto instalará:

CRDs (EventBus, Sensor, EventSource)

Controllers (eventbus-controller, eventsource-controller, sensor-controller)

## Paso 3. Verificar que los pods estén corriendo:
```bash
kubectl get pods -n argo-events
```

*SOLUCIÓN CORRECTA: Instalar todos los controladores de Argo Events (incluye el eventsource-controller)
Apliquemos el manifiesto completo recomendado por la documentación oficial para que incluya los tres controladores:*

```bash
kubectl apply -n argo-events -f https://github.com/argoproj/argo-events/releases/download/v1.8.1/install.yaml
```

🔁 Esto instalará correctamente:
```bash
eventsource-controller
```
Y sus roles/CRDs necesarios

```
kubectl get pods -n argo-events
```

## PASO 3: Crear el EventBus (obligatorio)
El EventBus es como el "bus de eventos" central que conecta EventSources con Sensors. Usaremos el más simple: native.

*🧾 Archivo: eventbus.yaml*

```yaml
apiVersion: argoproj.io/v1alpha1
kind: EventBus
metadata:
  name: default
  namespace: argo-events
spec:
  nats:
    native:
      replicas: 1
```

▶️ Aplicar:
```
kubectl apply -f eventbus.yaml
```

Verifica:

```
kubectl get eventbus -n argo-events
```
Debe decir STATUS: Configured y Deployed.

## ✅ PASO 4: Crear el EventSource (GitLab Webhook)
Creamos el EventSource que escucha eventos tipo POST en un endpoint /push.

🧾 Archivo: eventsource.yaml
```yaml
apiVersion: argoproj.io/v1alpha1
kind: EventSource
metadata:
  name: gitlab-webhook
  namespace: argo-events
spec:
  service:
    ports:
      - port: 12000
        targetPort: 12000
    type: LoadBalancer
  webhook:
    frontend-push:
      endpoint: /push
      method: POST
      port: "12000"  # ¡Importante! DEBE SER string
```
*Este es un ejemplo del evento creado para el fronted de gestion academica Yatic*


▶️ Aplicar:
```
kubectl apply -f eventsource.yaml
```


Verifica:
```
kubectl get pods -n argo-events -l eventsources.argoproj.io/eventsource-name=gitlab-webhook
kubectl get svc -n argo-events
```

Deberías ver algo como:
![alt text](/Images/image-1.png)

## ✅ PASO 5: Crear el Sensor que reacciona al Webhook

El Sensor escucha eventos del EventSource y lanza un Workflow en respuesta (o lo que tú definas como trigger).

*🧾 Archivo: sensor.yaml*
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Sensor
metadata:
  name: trigger-frontend-deploy
  namespace: argo-events
spec:
  dependencies:
    - name: gitlab-push
      eventSourceName: gitlab-webhook
      eventName: frontend-push  # Debe coincidir con tu EventSource
     
  triggers:
    - template:
        name: run-frontend-workflow
        argoWorkflow:
          group: argoproj.io
          version: v1alpha1
          resource: workflows
          operation: submit
          source:
            resource:
             
              apiVersion: argoproj.io/v1alpha1
              kind: Workflow
              metadata:
                generateName: gestion-academica-cd-
                namespace: argo
              spec:
                entrypoint: pipeline
                serviceAccountName: argo-workflow
                # Configuración de recursos globales
                podGC:
                  strategy: OnWorkflowCompletion
                volumes:
                  - name: workdir
                    persistentVolumeClaim:
                      claimName: pvc-argo
                  - name: git-ssh-key
                    secret:
                      secretName: gitlab-ssh-key
                      defaultMode: 0400
                  - name: harbor-creds
                    secret:
                      secretName: harbor-credentials
                      items:
                        - key: .dockerconfigjson
                          path: config.json
                  # Volumen para las variables de entorno
                  - name: env-variables
                    secret:
                      secretName: frontend-env-variables
                templates:
                  - name: pipeline
                    dag:
                      tasks:
                        - name: clone-repo
                          template: git-clone
                        - name: validate-dockerfile
                          template: validate-build-context
                          dependencies: [clone-repo]
                          
                        #  Crear archivo .env
                        - name: create-env-file
                          dependencies: [validate-dockerfile]
                          template: create-env-file
                        - name: build-push-image
                          dependencies: [create-env-file]  # Cambiada la dependencia
                          template: kaniko-build-push
                          arguments:
                            parameters:
                              - name: commit-hash
                                value: "{{tasks.clone-repo.outputs.parameters.commit-hash}}"
                        - name: verify-image
                          dependencies: [build-push-image]
                          template: verify-image-exists
                          arguments:
                            parameters:
                              - name: commit-hash
                                value: "{{tasks.clone-repo.outputs.parameters.commit-hash}}"
                        - name: update-gitops
                          dependencies: [verify-image]
                          template: update-gitops-repo
                          arguments:
                            parameters:
                              - name: commit-hash
                                value: "{{tasks.clone-repo.outputs.parameters.commit-hash}}"
                  - name: git-clone
                    script:
                      image: alpine/git
                      command: [sh]
                      source: |
                        set -ex
                        mkdir -p /workdir
                        rm -rf /workdir/* 
                        cd /workdir
                        echo "Configurando SSH..."
                        mkdir -p ~/.ssh
                        cp /ssh-key/id_rsa ~/.ssh/id_rsa
                        chmod 600 ~/.ssh/id_rsa
                        ssh-keyscan -t rsa gitlab.agetic.gob.bo >> ~/.ssh/known_hosts
                        echo "Clonando repositorio frontend..."
                        git clone git@gitlab.agetic.gob.bo:rodrigo.delacruz/gestion-academica-yatic-frontend.git
                        cd gestion-academica-yatic-frontend
                        
                        # Obtenemos información del commit
                        COMMIT_HASH=$(git rev-parse --short HEAD)
                        FULL_COMMIT_HASH=$(git rev-parse HEAD)
                        BRANCH=$(git rev-parse --abbrev-ref HEAD)
                        
                        echo "=== GIT INFO ==="
                        echo "Branch: $BRANCH"
                        echo "Commit hash (short): $COMMIT_HASH"
                        echo "Commit hash (full): $FULL_COMMIT_HASH"
                        echo "================="
                        
                        echo "$COMMIT_HASH" > /workdir/commit-hash.txt
                        
                        echo "Commit hash guardado en /workdir/commit-hash.txt:"
                        cat /workdir/commit-hash.txt
                      volumeMounts:
                        - name: workdir
                          mountPath: /workdir
                        - name: git-ssh-key
                          mountPath: /ssh-key
                      resources:
                        requests:
                          memory: "256Mi"
                          cpu: "100m"
                        limits:
                          memory: "512Mi"
                          cpu: "500m"
                    outputs:
                      parameters:
                        - name: commit-hash
                          valueFrom:
                            path: /workdir/commit-hash.txt
                  - name: validate-build-context
                    script:
                      image: alpine:latest
                      command: [sh]
                      source: |
                        set -ex
                        echo "=== VALIDANDO CONTEXTO DE BUILD ==="
                        
                        cd /workdir/gestion-academica-yatic-frontend
                        
                        echo "Contenido del directorio:"
                        ls -la
                        
                        echo "Verificando Dockerfile..."
                        if [ -f "Dockerfile" ]; then
                          echo "✅ Dockerfile encontrado"
                          echo "Contenido del Dockerfile:"
                          cat Dockerfile
                        else
                          echo "❌ Dockerfile NO encontrado"
                          exit 1
                        fi
                        
                        echo "Verificando package.json..."
                        if [ -f "package.json" ]; then
                          echo "✅ package.json encontrado"
                        else
                          echo "❌ package.json NO encontrado"
                        fi
                        
                        echo "=== VALIDACIÓN COMPLETADA ==="
                      volumeMounts:
                        - name: workdir
                          mountPath: /workdir
                      resources:
                        requests:
                          memory: "128Mi"
                          cpu: "100m"
                        limits:
                          memory: "256Mi"
                          cpu: "200m"
                  # NUEVO TEMPLATE: Crear archivo .env
                  - name: create-env-file
                    script:
                      image: alpine:latest
                      command: [sh]
                      source: |
                        set -ex
                        echo "=== CREANDO ARCHIVO .env ==="
                        
                        cd /workdir/gestion-academica-yatic-frontend
                        
                        echo "Creando archivo .env con variables de entorno..."
                        
                        # Crear el archivo .env con todas las variables
                        cat > .env << EOF
                        # Environment variables for Gestion Academica Frontend
                        NEXT_PUBLIC_APP_ENV=${NEXT_PUBLIC_APP_ENV}
                        NEXT_PUBLIC_SITE_NAME="${NEXT_PUBLIC_SITE_NAME}"
                        NEXT_PUBLIC_PATH="${NEXT_PUBLIC_PATH}"
                        NEXT_PUBLIC_BASE_URL="${NEXT_PUBLIC_BASE_URL}"
                        NEXT_PUBLIC_CIUDADANIA_URL="${NEXT_PUBLIC_CIUDADANIA_URL}"
                        NEXT_PUBLIC_FIRMADOR_URL="${NEXT_PUBLIC_FIRMADOR_URL}"
                        NEXT_PUBLIC_FILE_SIZE_MAX=${NEXT_PUBLIC_FILE_SIZE_MAX}
                        NEXT_PUBLIC_MOSPARO_HOST="${NEXT_PUBLIC_MOSPARO_HOST}"
                        NEXT_PUBLIC_MOSPARO_UUID="${NEXT_PUBLIC_MOSPARO_UUID}"
                        NEXT_PUBLIC_MOSPARO_PUBLICKEY="${NEXT_PUBLIC_MOSPARO_PUBLICKEY}"
                        EOF
                        
                        echo "✅ Archivo .env creado exitosamente"
                        echo "Contenido del archivo .env:"
                        cat .env
                        
                        echo "Verificando ubicación del archivo:"
                        ls -la .env
                        pwd
                        
                        echo "=== ARCHIVO .env LISTO ==="
                      volumeMounts:
                        - name: workdir
                          mountPath: /workdir
                        - name: env-variables
                          mountPath: /env-secrets
                      env:
                        # Todas las variables de entorno desde el secret
                        - name: NEXT_PUBLIC_APP_ENV
                          valueFrom:
                            secretKeyRef:
                              name: frontend-env-variables
                              key: NEXT_PUBLIC_APP_ENV
                        - name: NEXT_PUBLIC_SITE_NAME
                          valueFrom:
                            secretKeyRef:
                              name: frontend-env-variables
                              key: NEXT_PUBLIC_SITE_NAME
                        - name: NEXT_PUBLIC_PATH
                          valueFrom:
                            secretKeyRef:
                              name: frontend-env-variables
                              key: NEXT_PUBLIC_PATH
                        - name: NEXT_PUBLIC_BASE_URL
                          valueFrom:
                            secretKeyRef:
                              name: frontend-env-variables
                              key: NEXT_PUBLIC_BASE_URL
                        - name: NEXT_PUBLIC_CIUDADANIA_URL
                          valueFrom:
                            secretKeyRef:
                              name: frontend-env-variables
                              key: NEXT_PUBLIC_CIUDADANIA_URL
                        - name: NEXT_PUBLIC_FIRMADOR_URL
                          valueFrom:
                            secretKeyRef:
                              name: frontend-env-variables
                              key: NEXT_PUBLIC_FIRMADOR_URL
                        - name: NEXT_PUBLIC_FILE_SIZE_MAX
                          valueFrom:
                            secretKeyRef:
                              name: frontend-env-variables
                              key: NEXT_PUBLIC_FILE_SIZE_MAX
                        - name: NEXT_PUBLIC_MOSPARO_HOST
                          valueFrom:
                            secretKeyRef:
                              name: frontend-env-variables
                              key: NEXT_PUBLIC_MOSPARO_HOST
                        - name: NEXT_PUBLIC_MOSPARO_UUID
                          valueFrom:
                            secretKeyRef:
                              name: frontend-env-variables
                              key: NEXT_PUBLIC_MOSPARO_UUID
                        - name: NEXT_PUBLIC_MOSPARO_PUBLICKEY
                          valueFrom:
                            secretKeyRef:
                              name: frontend-env-variables
                              key: NEXT_PUBLIC_MOSPARO_PUBLICKEY
                      resources:
                        requests:
                          memory: "64Mi"
                          cpu: "50m"
                        limits:
                          memory: "128Mi"
                          cpu: "100m"
                  - name: kaniko-build-push
                    inputs:
                      parameters:
                        - name: commit-hash
                    container:
                      image: gcr.io/kaniko-project/executor:v1.9.0
                      command: ["/kaniko/executor"]
                      args:
                        - --context=/workdir/gestion-academica-yatic-frontend
                        - --dockerfile=/workdir/gestion-academica-yatic-frontend/Dockerfile
                        - --destination=putic.work.gd/frontend/gestion-academica:{{inputs.parameters.commit-hash}}
                        - --destination=putic.work.gd/frontend/gestion-academica:latest
                        - --skip-tls-verify
                        - --cache=true
                        - --verbosity=info
                        - --log-format=text
                        # Opciones adicionales para optimizar memoria
                        - --build-arg=NODE_OPTIONS=--max-old-space-size=4096
                      resources:
                        requests:
                          memory: "1.5Gi"
                          cpu: "800m"
                        # limits:
                         #memory: "3Gi"  # Ajustado a tu cluster
                         # cpu: "1500m"
                      volumeMounts:
                        - name: workdir
                          mountPath: /workdir
                        - name: harbor-creds
                          mountPath: /kaniko/.docker
                      env:
                        - name: DOCKER_CONFIG
                          value: /kaniko/.docker
                  - name: verify-image-exists
                    inputs:
                      parameters:
                        - name: commit-hash
                    script:
                      image: alpine:latest
                      command: [sh]
                      source: |
                        set -ex
                        apk add --no-cache curl
                        
                        COMMIT_HASH="{{inputs.parameters.commit-hash}}"
                        REGISTRY="putic.work.gd"
                        IMAGE_NAME="frontend/gestion-academica"
                        
                        echo "=== VERIFICANDO IMAGEN EN REGISTRY ==="
                        echo "Registry: $REGISTRY"
                        echo "Image: $IMAGE_NAME"
                        echo "Tag: $COMMIT_HASH"
                        
                        # Intentamos verificar si la imagen existe
                        echo "Verificando conectividad con registry..."
                        if curl -k -f "https://$REGISTRY/v2/" > /dev/null 2>&1; then
                          echo "✅ Registry accesible"
                        else
                          echo "❌ No se puede acceder al registry"
                        fi
                        
                        echo "=== VERIFICACIÓN COMPLETADA ==="
                      resources:
                        requests:
                          memory: "64Mi"
                          cpu: "50m"
                       # limits:
                       #   memory: "128Mi"
                       #   cpu: "100m"
                  - name: update-gitops-repo
                    inputs:
                      parameters:
                        - name: commit-hash
                    script:
                      image: alpine/git
                      command: [sh]
                      source: |
                        set -ex
                        
                        # Instalamos herramientas necesarias
                        apk add --no-cache sed
                        
                        echo "=== ACTUALIZANDO REPO GITOPS ==="
                        COMMIT_HASH="{{inputs.parameters.commit-hash}}"
                        IMAGE_NAME="putic.work.gd/frontend/gestion-academica"
                        echo "Commit hash recibido: $COMMIT_HASH"
                        echo "Imagen: $IMAGE_NAME:$COMMIT_HASH"
                        
                        echo "Limpiando directorio /workdir/gitops si existe..."
                        rm -rf /workdir/gitops
                        echo "Configurando SSH para GitLab..."
                        mkdir -p ~/.ssh
                        cp /ssh-key/id_rsa ~/.ssh/id_rsa
                        chmod 600 ~/.ssh/id_rsa
                        ssh-keyscan -t rsa gitlab.agetic.gob.bo >> ~/.ssh/known_hosts
                        echo "Clonando repo GitOps..."
                        git clone git@gitlab.agetic.gob.bo:ci-cd-pruebas/argo-cd.git /workdir/gitops
                        cd /workdir/gitops
                        
                        # Verificamos la estructura del repo
                        echo "Estructura del repo GitOps:"
                        find . -name "*.yaml" -o -name "*.yml" | head -10
                        
                        # Navegamos al directorio correcto
                        if [ -d "charts/gestion-academica" ]; then
                          cd charts/gestion-academica
                        elif [ -d "applications/gestion-academica" ]; then  
                          cd applications/gestion-academica
                        else
                          echo "❌ No se encontró el directorio de la aplicación"
                          echo "Directorios disponibles:"
                          ls -la
                          exit 1
                        fi
                        echo "Estado actual de values.yaml:"
                        if [ -f "values.yaml" ]; then
                          cat values.yaml
                        else
                          echo "❌ values.yaml no encontrado"
                          echo "Archivos disponibles:"
                          ls -la
                          exit 1
                        fi
                        echo "Actualizando values.yaml..."
                        
                        # Backup del archivo original
                        cp values.yaml values.yaml.bak
                        
                        # Actualizamos repository y tag
                        if grep -q "repository:" values.yaml; then
                          sed -i "s|repository:.*|repository: $IMAGE_NAME|g" values.yaml
                        fi
                        
                        if grep -q "tag:" values.yaml; then
                          sed -i "s|tag:.*|tag: \"$COMMIT_HASH\"|g" values.yaml
                        fi
                        echo "Contenido actualizado de values.yaml:"
                        cat values.yaml
                        
                        echo "Diferencias:"
                        diff values.yaml.bak values.yaml || true
                        echo "Configurando git user..."
                        git config user.name "argo-cd-bot"
                        git config user.email "argo-cd@agetic.gob.bo"
                        
                        echo "Verificando cambios..."
                        git status
                        git add values.yaml
                        
                        if git diff --staged --quiet; then
                          echo "No hay cambios para commitear"
                        else
                          git commit -m "🚀 Update image to $IMAGE_NAME:$COMMIT_HASH [skip ci]"
                          git push origin main
                          echo "✅ Cambios pusheados exitosamente"
                        fi
                        
                        echo "=== GITOPS ACTUALIZADO ==="
                      volumeMounts:
                        - name: workdir
                          mountPath: /workdir
                        - name: git-ssh-key
                          mountPath: /ssh-key
                      resources:
                        requests:
                          memory: "256Mi"
                          cpu: "100m"
                        limits:
                          memory: "512Mi"
                          cpu: "500m"
      retryStrategy:
        limit: 3
```
*🔁 Esto genera un Workflow cada vez que GitLab hace push al endpoint /push.*

### ▶️ Aplicar:
```bash
kubectl apply -f sensor.yaml
```

## ✅ PASO 6: Obtener la URL del Webhook
Necesitas esta URL para configurar GitLab.

### ▶️ Comando para obtener la IP y puerto:
```bash
kubectl get svc -n argo-events
```
 *Busca la línea como:*
 ![alt text](Images/image-2.png)

### Despues exponemos esa ip como LoadBalancer a una ip pública
*Buscamos el pod que expone la ip externa*
 ![alt text](Images/image-3.png)

*Editamos el servicio y la cambiamos a LoadBalancer y guardamos la configuracion*
 ![alt text](Images/image-4.png)
############################################################


## CONFIGURACION DEL WEBHOOKS EN GITLAB

### Paso 1
*En la seccion de URL copiamos la siguiente direccion*
```
http://200.9.165.139:12000/push
```
![alt text](Images/image-9.png)

En Triger seleccionamos *Push events*
 ################################################################
## para aplicar cambios en el sensor.yaml
### PRimero eliminamos el sensor
```
kubectl delete sensor trigger-frontend-deploy -n argo-events
```
## despues lo aplicacmos 
```
kubectl apply -f sensor.yaml
```
Esto garantiza que el pod se regenere con la nueva lógica sin residuos previos.


## Ejemplo del sensor usado para el despliegue del fronted de yatic_gestion_academica

*Archivo sensor.yaml*

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Sensor
metadata:
  name: trigger-frontend-deploy
  namespace: argo-events
spec:
  dependencies:
    - name: gitlab-push
      eventSourceName: gitlab-webhook
      eventName: frontend-push
  triggers:
    - template:
        name: run-frontend-workflow
        argoWorkflow:
          group: argoproj.io
          version: v1alpha1
          resource: workflows
          operation: submit
          source:
            resource:
              apiVersion: argoproj.io/v1alpha1
              kind: Workflow
              metadata:
                generateName: gestion-academica-cd-
                namespace: argo
              spec:
                workflowTemplateRef:
                  name: frontend-pipeline
                arguments:
                  parameters:
                    - name: environment
                      value: preprod
                    - name: commit-hash
                      value: ""
      retryStrategy:
        limit: 3
```
## Este sensor llamara a que se ejecute el template *frontend-pipeline*
*El template fronted-pipeline esta en la seccion de argo_workflows.md*


# Problema de 5 workflwos simultaneos
## Solución: Arreglar Permisos RBAC
Crear ClusterRole y ClusterRoleBinding
```
nano rbac-fix.yaml
```

## Con el siguiente contenido 
```
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: argo-events-workflow-trigger
rules:
  - apiGroups:
      - argoproj.io
    resources:
      - workflows
    verbs:
      - create
      - get
      - list
      - watch
      - update
      - patch
      - delete

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: argo-events-workflow-trigger-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: argo-events-workflow-trigger
subjects:
  - kind: ServiceAccount
    name: default
    namespace: argo-events
```

## 2 Aplicar el RBAC fix
```
kubectl apply -f rbac-fix.yaml 
```

##  Verificar que los permisos funcionan
```
kubectl auth can-i create workflows --as=system:serviceaccount:argo-events:default -n argo
kubectl auth can-i list workflows --as=system:serviceaccount:argo-events:default -n argo
```
## 4. Reiniciar el Sensor (Opcional)
```
kubectl delete pod -n argo-events -l sensor-name=trigger-fron
```

## 5. Configurar Retry Strategy Correctamente
**También deberías editar tu sensor para mejorar el retry:
bashkubectl edit sensor trigger-frontend-deploy -n argo-events**

### Y modificar:
```
yamltriggers:
- retryStrategy:
    limit: 3
    backOff:
      duration: "1s"
      factor: 2
      maxDuration: "30s"
  template:
    # ... resto de configuración
```

## Test de Verificación
Después de aplicar el RBAC:

Haz un push de prueba
Monitorea los logs:

```
bashkubectl logs -n argo-events -l sensor-name=trigger-frontend-deploy -f
```




