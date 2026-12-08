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
cambios/
└── tema-claro.yaml          Parche para demostrar el RollingUpdate (tema claro + change-cause)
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
kubectl patch deployment grafana -n monitoreo --patch-file cambios/tema-claro.yaml
kubectl rollout status deployment/grafana -n monitoreo
kubectl rollout history deployment/grafana -n monitoreo
kubectl rollout undo deployment/grafana -n monitoreo
```

> **Recursos:** Grafana 13 usa unos 410 MiB de memoria al arrancar. Con un límite
> de 256 MiB los Pods terminaban en `OOMKilled`, por eso el límite es de **512 MiB**
> (petición de 192 MiB).

---

## Evidencias de la ejecución

Clúster local **k3s v1.35** (Colima), **Grafana 13.3.3**. Todas las capturas están en
[`docs/capturas/`](docs/capturas/) y son la salida real de los comandos.

### 1. ReplicaSet

| Prueba | Resultado | Captura |
|---|---|---|
| Crear el ReplicaSet | 3 Pods `grafana-rs-*` en ejecución | [02](docs/capturas/02-replicaset-aplicar.png), [03](docs/capturas/03-replicaset-pods.png) |
| Eliminar un Pod | El ReplicaSet crea uno nuevo al instante (`SuccessfulCreate`) | [04](docs/capturas/04-replicaset-autorreparacion.png) |
| Escalar a 5 | `kubectl scale` crea 2 Pods más | [05](docs/capturas/05-replicaset-escalar.png) |
| Cambiar el template | El template cambia, pero **los Pods existentes no**: el ReplicaSet no hace actualizaciones | [06](docs/capturas/06-replicaset-limite.png) |

| Autorreparación | Límite del ReplicaSet |
|---|---|
| ![](docs/capturas/04-replicaset-autorreparacion.png) | ![](docs/capturas/06-replicaset-limite.png) |

### 2. Deployment y exposición

El Deployment crea su propio ReplicaSet (`grafana-<hash>`) con 3 Pods; el Service
NodePort publica Grafana en el puerto **30300** ([08](docs/capturas/08-deployment-aplicar.png),
[09](docs/capturas/09-deployment-recursos.png), [10](docs/capturas/10-acceso-nodeport.png)).

![Recursos del Deployment](docs/capturas/09-deployment-recursos.png)

| Inicio de sesión | Dashboard cargado por provisioning |
|---|---|
| ![](docs/capturas/11-grafana-login.png) | ![](docs/capturas/12-grafana-dashboard.png) |

La fuente de datos **TestData** y el dashboard *Demo - Grafana en Kubernetes* se
cargan solos desde los ConfigMaps ([13](docs/capturas/13-grafana-datasource.png)).
Los valores del dashboard son datos de prueba generados por TestData.

### 3. RollingUpdate, historial y rollback

| Paso | Qué pasó | Captura |
|---|---|---|
| Parche `cambios/tema-claro.yaml` | Pods reemplazados de uno en uno, sin bajar de 3 disponibles | [14](docs/capturas/14-rolling-update.png) |
| Después del cambio | ReplicaSet nuevo con 3 Pods y el anterior en 0; historial con 2 revisiones | [15](docs/capturas/15-replicasets-historial.png), [16](docs/capturas/16-grafana-tema-claro.png) |
| `kubectl rollout undo` | El ReplicaSet original vuelve a 3 Pods; la revisión 1 pasa a ser la 3 | [17](docs/capturas/17-rollback.png), [18](docs/capturas/18-rollback-historial.png), [20](docs/capturas/20-grafana-tras-rollback.png) |
| Eliminar un Pod del Deployment | Su ReplicaSet lo repone | [19](docs/capturas/19-deployment-autorreparacion.png) |

![Historial](docs/capturas/15-replicasets-historial.png)

| Antes (revisión 1, oscuro) | Después del RollingUpdate (revisión 2, claro) |
|---|---|
| ![](docs/capturas/12-grafana-dashboard.png) | ![](docs/capturas/16-grafana-tema-claro.png) |

## Conclusiones

- El **ReplicaSet** garantiza la cantidad de Pods (autorreparación y escalado), pero no sabe actualizar.
- El **Deployment** agrega lo que falta para producción: RollingUpdate sin cortes, historial y rollback.
- El **Service NodePort** expone la plataforma fuera del clúster en un puerto fijo.
