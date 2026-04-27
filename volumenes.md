
## Volumenes


## Que el pvc tenga la siguiente configuracion 

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-argo
  namespace: argo
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 10Gi
  storageClassName: nfs-sc
  ```

## Lo aplicamos 

Luego puedes monitorear la ejecución del workflow con:

```bash
kubectl apply -f pvc.yaml
```

Y luego confirma:

```bash
kubectl get pvc pvc-argo -n argo -o wide
```

![alt text](/Images/image-14.png)

*Con esto*

## Para que ✅ Tu PVC pvc-argo ahora funciona perfectamente con RWX
Está usando nfs-sc como StorageClass ✔️

Soporta lectura y escritura desde múltiples pods al mismo tiempo ✔️

Argo Workflows puede volver a usar este volumen compartido entre todos los pasos ✔️

