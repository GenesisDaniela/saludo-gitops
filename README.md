# saludo-gitops

Estado de los ambientes de [saludo-service](https://github.com/GenesisDaniela/saludo-service). ArgoCD revisa la rama `main` y deja el clúster igual a lo que dice este repositorio.

## Estructura

| Carpeta | Contenido |
|---|---|
| [argocd/](argocd) | Una aplicación de ArgoCD por ambiente |
| [envs/](envs) | Versión del chart (`Chart.yaml`) y valores propios (`values.yaml`) de cada ambiente |
| [cluster/](cluster) | Valores para instalar ArgoCD y metrics-server |

## Ambientes

| | Valor por defecto | dev | prod |
|---|---|---|---|
| Réplicas | 1 | 1 | 2 a 4 según CPU |
| CPU reservada | 100m | 100m | 200m |
| Memoria (reserva / límite) | 256Mi / 384Mi | 256Mi / 384Mi | 384Mi / 512Mi |
| PodDisruptionBudget | No | No | Mínimo 1 pod |
| Nivel de log | INFO | DEBUG | INFO |
| Cómo cambia de versión | | Automático con cada commit | Manual con **Promote to prod** |

## Crear el clúster

```bash
kind create cluster --name saludo
helm repo add argo https://argoproj.github.io/argo-helm
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
helm install metrics-server metrics-server/metrics-server --version 3.14.0 -n kube-system -f cluster/values-metrics-server.yaml
helm install argocd argo/argo-cd --version 10.20.9 -n argocd --create-namespace -f cluster/values-argocd.yaml --wait
kubectl apply -f argocd/
```

Para entrar a ArgoCD en https://localhost:8080 con el usuario `admin`:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Para probar el servicio de dev:

```bash
kubectl -n saludo-dev port-forward svc/saludo-dev 8081:80
curl http://localhost:8081/hola
```

## Operación

- **Desplegar en prod:** Actions → Promote to prod → Run workflow. Copia a prod la versión que está en dev.
- **Cambiar la configuración:** editar `envs/<ambiente>/values.yaml` y hacer commit.
- **Volver a la versión anterior:** `git revert` del commit que cambió la versión.

Los cambios hechos a mano en el clúster no se conservan: ArgoCD los revierte.
