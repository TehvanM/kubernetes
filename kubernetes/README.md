# Kubernetes k3s labor

## Sisu

- `nginx-pod.yaml` – lihtne nginx Pod YAML-ist
- `nginx-deployment.yaml` – nginx Deployment (replicas, self-healing, scaling, rolling update)
- `nginx-service.yaml` – ClusterIP Service nginx Pod’ide jaoks
- `nginx-nodeport.yaml` – NodePort Service, et nginx oleks väljast ligipääsetav
- `postgres.yaml` – PostgreSQL Secret + Deployment + Service (2-tier näide)

## Kuidas kasutada

1. Logi Ubuntusse ja mine labori kausta:
   ```bash
   cd ~/k8s-lab
   ```

2. Loo/uuenda ressursid:
   ```bash
   kubectl apply -f nginx-pod.yaml
   kubectl apply -f nginx-deployment.yaml
   kubectl apply -f nginx-service.yaml
   kubectl apply -f nginx-nodeport.yaml
   kubectl apply -f postgres.yaml
   ```

3. Kontrolli staatust:
   ```bash
   kubectl get pods
   kubectl get deployments
   kubectl get services
   ```

4. NodePort test (näide):
   ```bash
   curl http://<ip_address>:30080
   ```

## Autor
   Stever
