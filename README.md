# Grafana en Kubernetes con Deployment y ReplicaSet

Despliegue de **Grafana** (plataforma de visualización y monitoreo) en
Kubernetes aplicando los conceptos de **ReplicaSet** y **Deployment**, y su
exposición fuera del clúster con un **Service NodePort**.

## Estructura

```
replicaset/
└── grafana-replicaset.yaml  ReplicaSet puro con 3 Pods de Grafana (demostración del concepto)
k8s/
├── 00-namespace.yaml        Namespace "monitoreo"
├── 01-secret.yaml           Usuario y contraseña del administrador
├── 02-configmaps.yaml       Fuente de datos y dashboard cargados al arrancar (provisioning)
├── 03-deployment.yaml       Deployment de Grafana: 3 réplicas, RollingUpdate, probes, recursos
└── 04-service.yaml          Service NodePort 30300 con afinidad de sesión
```

## Conceptos aplicados

| Objeto | Qué hace | Dónde se ve en este repo |
|---|---|---|
| **Pod** | Unidad mínima: uno o más contenedores que comparten red y almacenamiento | Cada réplica de Grafana |
| **ReplicaSet** | Mantiene siempre *N* Pods idénticos; si uno muere crea otro (auto-reparación) | `replicaset/grafana-replicaset.yaml` y los ReplicaSets que crea el Deployment |
| **Deployment** | Administra ReplicaSets: crea uno nuevo por cada versión, actualiza sin cortes (RollingUpdate), guarda historial y permite rollback | `k8s/03-deployment.yaml` |
| **Service** | Da una IP y un nombre estables a un grupo de Pods y los expone (NodePort) | `k8s/04-service.yaml` |

### ¿Por qué Deployment y no solo ReplicaSet?

Un ReplicaSet solo garantiza la cantidad de Pods. Si se cambia la imagen en un
ReplicaSet, los Pods existentes **no** se actualizan. El Deployment, en cambio,
crea un ReplicaSet nuevo con la nueva versión y va moviendo Pods de uno a otro
(`maxSurge: 1`, `maxUnavailable: 0`), sin dejar el servicio caído, y conserva
los ReplicaSets anteriores para volver atrás con `kubectl rollout undo`.

## Usos

**De Deployment y ReplicaSet**

- Alta disponibilidad: si un Pod o un nodo falla, el ReplicaSet lo reemplaza solo.
- Escalado horizontal manual (`kubectl scale`) o automático con un HPA.
- Actualizaciones sin tiempo de inactividad (RollingUpdate) y rollback inmediato.
- Historial de versiones desplegadas (`kubectl rollout history`).
- Base para estrategias como Canary o Blue/Green (Argo Rollouts, Flagger).

**De Grafana**

- Dashboards de métricas de infraestructura y aplicaciones (Prometheus, InfluxDB, Loki, Elasticsearch, bases SQL).
- Monitoreo de clústeres Kubernetes: CPU, memoria, Pods, nodos.
- Alertas por correo, Teams, Slack o webhooks cuando una métrica cruza un umbral.
- Observabilidad de negocio: ventas, usuarios activos, tiempos de respuesta.
- Un único panel para equipos de desarrollo, operaciones y negocio.

## Uso

```bash
# 1. ReplicaSet (demostración)
kubectl apply -f k8s/00-namespace.yaml -f replicaset/grafana-replicaset.yaml
kubectl get rs,pods -n monitoreo -l app=grafana-rs
kubectl delete pod -n monitoreo <un-pod-grafana-rs>   # el ReplicaSet crea otro
kubectl scale rs grafana-rs -n monitoreo --replicas=5
kubectl delete rs grafana-rs -n monitoreo

# 2. Deployment + Service
kubectl apply -f k8s/
kubectl rollout status deployment/grafana -n monitoreo
kubectl get deploy,rs,pods,svc -n monitoreo -l app=grafana

# 3. Acceso a Grafana (usuario admin / contraseña en k8s/01-secret.yaml)
kubectl port-forward -n monitoreo svc/grafana 3000:80
# o directamente http://<IP-del-nodo>:30300

# 4. Actualización sin cortes y rollback
kubectl set image deployment/grafana grafana=grafana/grafana:13.4.0 -n monitoreo
kubectl annotate deployment/grafana -n monitoreo kubernetes.io/change-cause="Actualización a 13.4.0" --overwrite
kubectl rollout status deployment/grafana -n monitoreo
kubectl rollout history deployment/grafana -n monitoreo
kubectl rollout undo deployment/grafana -n monitoreo
```
