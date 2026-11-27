# Kubernetes monitoring lab

Two Nginx replicas with probes and resource limits. Monitoring uses kube-prometheus-stack.

## Run

Requires Docker, kind, kubectl and Helm.

```bash
kind create cluster --name monitoring
kubectl apply -f k8s/
kubectl rollout status deployment/demo-web
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace -f monitoring/values.yaml
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
```

Grafana: http://localhost:3000. Use the admin password stored in the chart's Kubernetes secret (monitoring-grafana). Check pod CPU and memory in the Kubernetes dashboards.

```bash
kubectl scale deployment demo-web --replicas=3
kubectl get pods
kind delete cluster --name monitoring
```

## Русский

Локальный Kubernetes-стенд: Deployment, Service, проверки готовности, лимиты ресурсов и мониторинг через Helm. CI проверяет развёртывание Nginx в kind; мониторинг устанавливается отдельно.
