# INSTALACION 
## 1.Crear namespace:

```bash
kubectl create namespace argo
```

## 2. Opción 1: Aplicar directamente desde la URL (más fácil)
```bash
kubectl apply -n argo -f https://github.com/argoproj/argo-workflows/releases/download/v3.5.5/install.yaml
```

## 3. Verificar que los pods estén corriendo
```bash
kubectl get pods -n argo
```
Deberías ver algo como:

![alt text](/Images/image-21.png)


## 4. Crear permisos para workflows

### Crear ClusterRoleBinding para el ServiceAccount default
```bash
kubectl create clusterrolebinding default-admin --clusterrole=admin --serviceaccount=argo:default
```

## 5. Acceder a la UI
Opción A: Port Forward (más fácil)
```bash
kubectl -n argo port-forward deployment/argo-server 2746:2746
```

## Editar el deployment 
ctrl + : deploy
![alt text](/Images/image-31.png)

Añadimos 
```yaml 
  - --auth-mode=server
  - --secure=false  # Esta línea deshabilita HTTPS
```
y el scheme cambiamos de HTTPS A HTTP
![alt text](/Images/image-33.png)


## Instalar el CLI de Argo Workflows.
Descargar el CLI de Argo Workflows
```bash
curl -sLO https://github.com/argoproj/argo-workflows/releases/latest/download/argo-linux-amd64.gz
```

## Descomprimir
```bash
gunzip argo-linux-amd64.gz
```

## Hacer ejecutable
```bash
chmod +x argo-linux-amd64
```

## Mover al PATH
```bash
sudo mv argo-linux-amd64 /usr/local/bin/argo
```

## Verificar la instalación
```bash
argo version
```


## para ejecutar los workflows desde el sensor crear el ServiceAccount
✅ Solución:
## Crea el ServiceAccount argo-workflow :

````bash
kubectl create serviceaccount argo-workflow -n argo
````


## Ejemplo de template usado para el Frontend de Gestion Academica Yatic
*El archivo frontend-workflow-template.yaml que llamada al template fronted-pipeline*

```yaml
apiVersion: argoproj.io/v1alpha1
kind: WorkflowTemplate
metadata:
  name: frontend-pipeline
  namespace: argo
spec:
  entrypoint: pipeline
  serviceAccountName: argo-workflow
  podGC:
    strategy: OnWorkflowCompletion
  arguments:
    parameters:
      - name: environment
      - name: commit-hash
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
        secretName: harbor-argo
        items:
          - key: .dockerconfigjson
            path: config.json
    - name: env-variables
      secret:
        secretName: frontend-env-variables-{{workflow.parameters.environment}}
  templates:
    - name: pipeline
      dag:
        tasks:
          - name: clone-repo
            template: git-clone
          - name: validate-dockerfile
            dependencies: [clone-repo]
            template: validate-build-context
          - name: create-env-file
            dependencies: [validate-dockerfile]
            template: create-env-file
          - name: build-push-image
            dependencies: [create-env-file]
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
          - name: get-image-digest
            dependencies: [verify-image]
            template: get-image-digest
            arguments:
              parameters:
                - name: commit-hash
                  value: "{{tasks.clone-repo.outputs.parameters.commit-hash}}"
          - name: update-gitops
            dependencies: [get-image-digest]
            template: update-gitops-repo
            arguments:
              parameters:
                - name: commit-hash
                  value: "{{tasks.clone-repo.outputs.parameters.commit-hash}}"
                - name: environment
                  value: "{{workflow.parameters.environment}}"
                - name: image-digest
                  value: "{{tasks.get-image-digest.outputs.parameters.image-digest}}"

    - name: git-clone
      script:
        image: alpine/git
        command: [sh]
        source: |
          set -ex
          mkdir -p /workdir
          mkdir -p /workdir/{{workflow.name}}
          cd /workdir/{{workflow.name}}

          rm -rf gestion-academica-yatic-frontend
          mkdir -p ~/.ssh
          cp /ssh-key/id_rsa ~/.ssh/id_rsa
          chmod 600 ~/.ssh/id_rsa
          ssh-keyscan -t rsa gitlab.agetic.gob.bo >> ~/.ssh/known_hosts
          git clone git@gitlab.agetic.gob.bo:rodrigo.delacruz/gestion-academica-yatic-frontend.git
          cd gestion-academica-yatic-frontend

          COMMIT_HASH=$(git rev-parse --short HEAD)
          echo "$COMMIT_HASH" > /workdir/{{workflow.name}}/commit-hash.txt


        volumeMounts:
          - name: workdir
            mountPath: /workdir
          - name: git-ssh-key
            mountPath: /ssh-key
      outputs:
        parameters:
          - name: commit-hash
            valueFrom:
              path: /workdir/{{workflow.name}}/commit-hash.txt

    - name: validate-build-context
      script:
        image: alpine:latest
        command: [sh]
        source: |
          set -ex
          cd /workdir/{{workflow.name}}/gestion-academica-yatic-frontend

          ls -la
          if [ -f "Dockerfile" ]; then
            echo "✅ Dockerfile encontrado"
            cat Dockerfile
          else
            echo "❌ Dockerfile NO encontrado"
            exit 1
          fi
          if [ -f "package.json" ]; then
            echo "✅ package.json encontrado"
          else
            echo "❌ package.json NO encontrado"
          fi
        volumeMounts:
          - name: workdir
            mountPath: /workdir

    - name: create-env-file
      script:
        image: alpine:latest
        command: [sh]
        source: |
          set -ex
          echo "📂 Cambiando a directorio de frontend..."
          cd /workdir/{{workflow.name}}/gestion-academica-yatic-frontend


          echo "📝 Creando archivo .env..."
          cat > .env << EOF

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
          echo "✅ .env creado. Contenido:"
          cat .env
        volumeMounts:
          - name: workdir
            mountPath: /workdir
          - name: env-variables
            mountPath: /env-secrets
        env:
          - name: NEXT_PUBLIC_APP_ENV
            valueFrom:
              secretKeyRef:
                name: frontend-env-variables-{{workflow.parameters.environment}}
                key: NEXT_PUBLIC_APP_ENV
          - name: NEXT_PUBLIC_SITE_NAME
            valueFrom:
              secretKeyRef:
                name: frontend-env-variables-{{workflow.parameters.environment}}
                key: NEXT_PUBLIC_SITE_NAME
          - name: NEXT_PUBLIC_PATH
            valueFrom:
              secretKeyRef:
                name: frontend-env-variables-{{workflow.parameters.environment}}
                key: NEXT_PUBLIC_PATH
          - name: NEXT_PUBLIC_BASE_URL
            valueFrom:
              secretKeyRef:
                name: frontend-env-variables-{{workflow.parameters.environment}}
                key: NEXT_PUBLIC_BASE_URL
          - name: NEXT_PUBLIC_CIUDADANIA_URL
            valueFrom:
              secretKeyRef:
                name: frontend-env-variables-{{workflow.parameters.environment}}
                key: NEXT_PUBLIC_CIUDADANIA_URL
          - name: NEXT_PUBLIC_FIRMADOR_URL
            valueFrom:
              secretKeyRef:
                name: frontend-env-variables-{{workflow.parameters.environment}}
                key: NEXT_PUBLIC_FIRMADOR_URL
          - name: NEXT_PUBLIC_FILE_SIZE_MAX
            valueFrom:
              secretKeyRef:
                name: frontend-env-variables-{{workflow.parameters.environment}}
                key: NEXT_PUBLIC_FILE_SIZE_MAX
          - name: NEXT_PUBLIC_MOSPARO_HOST
            valueFrom:
              secretKeyRef:
                name: frontend-env-variables-{{workflow.parameters.environment}}
                key: NEXT_PUBLIC_MOSPARO_HOST
          - name: NEXT_PUBLIC_MOSPARO_UUID
            valueFrom:
              secretKeyRef:
                name: frontend-env-variables-{{workflow.parameters.environment}}
                key: NEXT_PUBLIC_MOSPARO_UUID
          - name: NEXT_PUBLIC_MOSPARO_PUBLICKEY
            valueFrom:
              secretKeyRef:
                name: frontend-env-variables-{{workflow.parameters.environment}}
                key: NEXT_PUBLIC_MOSPARO_PUBLICKEY

    - name: kaniko-build-push
      inputs:
        parameters:
          - name: commit-hash
      container:
        image: gcr.io/kaniko-project/executor:v1.9.0
        command: ["/kaniko/executor"]
        args:

          - --context=/workdir/{{workflow.name}}/gestion-academica-yatic-frontend
          - --dockerfile=/workdir/{{workflow.name}}/gestion-academica-yatic-frontend/Dockerfile

          - --destination=putic.work.gd/frontend/gestion-academica:{{inputs.parameters.commit-hash}}
          - --destination=putic.work.gd/frontend/gestion-academica:latest
          - --skip-tls-verify
          - --cache=true
          - --verbosity=info
          - --log-format=text
          - --build-arg=NODE_OPTIONS=--max-old-space-size=4096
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
          echo "🆕 Verificando existencia de imagen en Harbor..."
          apk add --no-cache curl
          COMMIT_HASH="{{inputs.parameters.commit-hash}}"
          REGISTRY="putic.work.gd"
          IMAGE_NAME="frontend/gestion-academica"
          URL="https://${REGISTRY}/v2/${IMAGE_NAME}/manifests/${COMMIT_HASH}"
          echo "🌐 Verificando: $URL"
          AUTH=$(echo -n "robot$argo:3KzDUMHgqDscnmC43aP5TFREoTRlcAyd" | base64)
          MAX_RETRIES=5
          for i in $(seq 1 $MAX_RETRIES); do
            echo "🔁 Intento $i..."
            HTTP_CODE=$(curl -sk -o /dev/null -w "%{http_code}" \
                -H "Accept: application/vnd.docker.distribution.manifest.v2+json" \
                -H "Authorization: Basic $AUTH" \
                "$URL") || true
            echo "📥 HTTP_CODE: $HTTP_CODE"
            if [ "$HTTP_CODE" = "200" ]; then
              echo "✅ Imagen encontrada"
              exit 0
            fi
            sleep 5
          done
          echo "❌ Imagen no encontrada"
          exit 1

    - name: get-image-digest
      inputs:
        parameters:
          - name: commit-hash
      outputs:
        parameters:
          - name: image-digest
            valueFrom:
              path: /tmp/image-digest.txt
      script:
        image: curlimages/curl
        command: [sh]
        source: |
          set -ex
          COMMIT_HASH="{{inputs.parameters.commit-hash}}"
          IMAGE_NAME="frontend/gestion-academica"
          REGISTRY="putic.work.gd"
          AUTH=$(echo -n "robot$argo:3KzDUMHgqDscnmC43aP5TFREoTRlcAyd" | base64)
          DIGEST=$(curl -sk -H "Accept: application/vnd.docker.distribution.manifest.v2+json" \
            -H "Authorization: Basic $AUTH" \
            -I https://${REGISTRY}/v2/${IMAGE_NAME}/manifests/${COMMIT_HASH} | \
            grep -i Docker-Content-Digest | awk '{print $2}' | tr -d $'\r')

          echo "$DIGEST" > /tmp/image-digest.txt

    - name: update-gitops-repo
      inputs:
        parameters:
          - name: commit-hash
          - name: environment
          - name: image-digest

      script:
        image: alpine/git
        command: [sh]
        source: |
          set -ex
          apk add --no-cache sed curl yq
          COMMIT_HASH="{{inputs.parameters.commit-hash}}"
          ENV="{{inputs.parameters.environment}}"
          IMAGE_NAME="putic.work.gd/frontend/gestion-academica"
          DIGEST="{{inputs.parameters.image-digest}}"
          FULL_IMAGE="${IMAGE_NAME}:${COMMIT_HASH}@${DIGEST}"

    
          VALUES_FILE="values-${ENV}.yaml"

          rm -rf /workdir/{{workflow.name}}/gitops
          mkdir -p ~/.ssh
          cp /ssh-key/id_rsa ~/.ssh/id_rsa

          chmod 600 ~/.ssh/id_rsa
          ssh-keyscan -t rsa gitlab.agetic.gob.bo >> ~/.ssh/known_hosts
          git clone git@gitlab.agetic.gob.bo:ci-cd-pruebas/gitops-gestion-academica.git /workdir/{{workflow.name}}/gitops
          cd /workdir/{{workflow.name}}/gitops/projects/gestion-academica
          cp $VALUES_FILE ${VALUES_FILE}.bak
          diff ${VALUES_FILE}.bak ${VALUES_FILE} || true

          yq e '.imagen_frontend = "'$FULL_IMAGE'"' -i $VALUES_FILE
          git config user.name "argo-cd-bot"
          git config user.email "argo-cd@agetic.gob.bo"
          git add $VALUES_FILE
          if git diff --staged --quiet; then
            echo "⚠️ Sin cambios"
          else
            DATE=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
            DEFAULT_BRANCH=$(git remote show origin | awk '/HEAD branch/ {print $NF}')
            echo "🌿 Rama por defecto: $DEFAULT_BRANCH"
            git commit -m "🚀 Update image to $IMAGE_NAME:$COMMIT_HASH for $ENV at $DATE [skip ci]"
            git push origin "$DEFAULT_BRANCH"
          fi
          echo "📁 Usando ruta: /workdir/${ARGO_WORKFLOW_NAME}/"
          rm -rf /workdir/{{workflow.name}}

          if [ -z "$DIGEST" ]; then
          echo "❌ No se pudo obtener el digest de la imagen"
          exit 1
          fi

        volumeMounts:
          - name: workdir
            mountPath: /workdir
          - name: git-ssh-key
            mountPath: /ssh-key
```