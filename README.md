# Práctica Experimental N.° 8: Investigación Integral sobre Kubernetes y Orquestación de Contenedores

**Institución:** Instituto Superior Tecnológico de Turismo y Patrimonio Yavirac (Quito, Ecuador)  
**Integrantes:** Marlon Silva · Álvaro Becerra · Damián Llerena  
**Fecha:** 17 de diciembre de 2026  
**Norma académica:** APA 7.ª edición  

---

## Entregables incluidos en este repositorio

1. **Informe técnico en PDF (APA 7.ª ed.):** [docs/Practica8_Investigacion_Kubernetes_Yavirac.pdf](docs/Practica8_Investigacion_Kubernetes_Yavirac.pdf)
2. **Diagramas de arquitectura (SVG y PNG en alta resolución):**
   - Arquitectura integral de Kubernetes: [diagrams/arquitectura-kubernetes.svg](diagrams/arquitectura-kubernetes.svg) · [PNG](diagrams/arquitectura-kubernetes.png)
   - Caso de aplicación empresarial: [diagrams/caso-empresarial-kubernetes.svg](diagrams/caso-empresarial-kubernetes.svg) · [PNG](diagrams/caso-empresarial-kubernetes.png)
3. **Manifiestos YAML de Kubernetes validados:** organizados en [`manifests/`](manifests/) y [`manifests/enterprise-case/`](manifests/enterprise-case/).

---

## Arquitectura Integral de Kubernetes

![Arquitectura Integral de un Clúster de Kubernetes](diagrams/arquitectura-kubernetes.png)

---

## Estructura de Manifiestos YAML

### Recursos principales solicitados (`manifests/`)

| Archivo | Recurso (`kind`) | `apiVersion` | Propósito técnico |
| :--- | :--- | :--- | :--- |
| [`manifests/01-namespace.yaml`](manifests/01-namespace.yaml) | `Namespace` | `v1` | Aislamiento lógico del entorno `yavirac-prod` con etiquetas de *Pod Security Admission*. |
| [`manifests/02-configmap.yaml`](manifests/02-configmap.yaml) | `ConfigMap` | `v1` | Configuración no sensible desacoplada de la imagen (entorno, puertos y endpoints DNS internos). |
| [`manifests/03-secret.yaml`](manifests/03-secret.yaml) | `Secret` | `v1` | Plantilla segura de secretos (**sin credenciales reales**, usando placeholders `REPLACE_WITH_*`). |
| [`manifests/04-pvc.yaml`](manifests/04-pvc.yaml) | `PersistentVolumeClaim` | `v1` | Solicitud dinámica de almacenamiento persistente SSD (20 Gi, `ReadWriteOnce`). |
| [`manifests/05-deployment.yaml`](manifests/05-deployment.yaml) | `Deployment` | `apps/v1` | Despliegue *stateless* del Backend REST API (3 réplicas, `RollingUpdate`, sondas, `securityContext` endurecido). |
| [`manifests/06-service.yaml`](manifests/06-service.yaml) | `Service` | `v1` | Exposición interna estable (`ClusterIP`) con balanceo de carga y descubrimiento por CoreDNS. |
| [`manifests/07-ingress.yaml`](manifests/07-ingress.yaml) | `Ingress` | `networking.k8s.io/v1` | Enrutamiento HTTP/HTTPS Capa 7 (`/` y `/api`), terminación TLS y límite de tasa. |

### Manifiestos complementarios del Caso Empresarial (`manifests/enterprise-case/`)

Implementación completa de la arquitectura multicapa analizada en la **Sección 9** del informe:

![Arquitectura de la Solución Empresarial en Kubernetes](diagrams/caso-empresarial-kubernetes.png)

| Archivo | Recursos incluidos | Función en la solución |
| :--- | :--- | :--- |
| [`01-postgres-statefulset.yaml`](manifests/enterprise-case/01-postgres-statefulset.yaml) | `Service` (Headless) + `StatefulSet` | PostgreSQL 16 con identidad estable (`postgres-0`) y `volumeClaimTemplates` (50 Gi). |
| [`02-minio-storage.yaml`](manifests/enterprise-case/02-minio-storage.yaml) | `Service` + `StatefulSet` | Almacenamiento de objetos compatible con S3 (MinIO) con volumen persistente de 100 Gi. |
| [`03-frontend-deployment.yaml`](manifests/enterprise-case/03-frontend-deployment.yaml) | `Deployment` + `Service` | SPA Frontend servida con Nginx (2 réplicas con sondas de salud). |
| [`04-hpa-rbac.yaml`](manifests/enterprise-case/04-hpa-rbac.yaml) | `HorizontalPodAutoscaler` + `ServiceAccount` + `Role` + `RoleBinding` | Autoescalado del Backend (3–10 Pods) y permisos RBAC de mínimo privilegio. |
| [`05-network-policies.yaml`](manifests/enterprise-case/05-network-policies.yaml) | 4 × `NetworkPolicy` | Microsegmentación *Zero Trust* (denegación por defecto y permisos estrictos hacia PostgreSQL y MinIO). |

---

## Validación y aplicación de ejemplo

> **Nota de seguridad:** Antes de aplicar `03-secret.yaml` en un clúster real, sustituya los valores `REPLACE_WITH_*` mediante un gestor de secretos externo (*External Secrets Operator*, *Sealed Secrets* o HashiCorp Vault).

```bash
# 1. Aplicar los recursos base en orden lógico
kubectl apply -f manifests/01-namespace.yaml
kubectl apply -f manifests/02-configmap.yaml
kubectl apply -f manifests/03-secret.yaml
kubectl apply -f manifests/04-pvc.yaml
kubectl apply -f manifests/05-deployment.yaml
kubectl apply -f manifests/06-service.yaml
kubectl apply -f manifests/07-ingress.yaml

# 2. (Opcional) Aplicar la arquitectura empresarial completa
kubectl apply -f manifests/enterprise-case/

# 3. Verificar recursos en el namespace
kubectl get all,pvc,ingress,networkpolicy -n yavirac-prod
```

---

## Fuentes técnicas principales

- [Documentación oficial de Kubernetes](https://kubernetes.io/docs/)
- [Kubernetes Concepts](https://kubernetes.io/docs/concepts/)
- [K3s Documentation](https://docs.k3s.io/)
- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
- [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/)
- [Google Kubernetes Engine Documentation](https://cloud.google.com/kubernetes-engine/docs)
- [Azure Kubernetes Service Documentation](https://learn.microsoft.com/en-us/azure/aks/)
