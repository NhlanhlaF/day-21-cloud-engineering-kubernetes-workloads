# Kubernetes Workloads
Modern applications are increasingly built and packaged as containers.
A container packages an application together with the dependencies required to run it. This makes applications
more portable and consistent across different computing environments.
# Mission
Deploy a simple NGINX web application. 
# Kubernetes resources used
- Deployments
- ReplicaSets
- Services
- ConfigMaps
- Secrets
# Kubernetes Environment
- kubectl version --client 
![Check kubectl](./screenshots/01-kubectl-version-client.png)
- kubectl cluster-info 
![check cluster information](./screenshots/02-kubectl-cluster-info.png)
- kubectl get nodes
![List cluster nodes](./screenshots/03-kubectl-get-nodes.png)
- kubectl config current-context
![Check active context](./screenshots/04-kubectl-config-current-context.png) 
# Create isolated workspace
- kubectl create namespace day21
![Create the namespace](./screenshots/05-kubectl-create-namespace.png)
- kubectl config set-context --current --namespace=day21
![Set current context namespace](./screenshots/06-kubectl-get-context-current-namespace-day21.png)
- kubectl get namespace day21
![Verify namespace](./screenshots/07-kubectl-get-namespace-day21.png)
- kubectl config view --minify | grep namespace 
![Verify namespace setting](./screenshots/08-kubectl-config-view-minify-grep-namespace.png)
# Create ConfigMap
- kubectl apply -f 01-configmap.yaml
![Apply ConfigMap](./screenshots/09-kubectl-apply-f-01-configmap-yaml.png)
- kubectl get configmap web-content 
![Verify ConfigMap](./screenshots/10-kubectl-get-configmap-web-content.png)
- kubectl describe configmap web-content
![Verifying ConfigMap](./screenshots/11-kubectl-describe-configmap-web-content.png)
# Create Demo Secret
- kubectl apply -f 02-secret.yaml
![Apply the secret](./screenshots/12-kubectl-apply-f-02-secret-yaml.png)
- kubectl describe secret app-demo-secret
![Verify the secret](./screenshots/13-kubectl-describe-secret-app-demo-secret.png)
# Define the Deployment 
- kubectl apply -f 03-deployment.yaml
![Apply the deployment](./screenshots/14-kubectl-apply-f-03-deployment-yaml.png)
- kubectl rollout status deployment/web
![Monitor the rollout](./screenshots/15-kubectl-rollout-status.png)
- kubectl get deployments
![List deployments](./screenshots/16-kubectl-get-deployments.png)
- kubectl get replicalsets
![display replicasets](./screenshots/17-kubectl-get-replicasets.png)
- kubectl get pods -o wide
![display pods](./screenshots/18-kubectl-get-pod-o-wide.png)
# Troubleshooting Pods
- kubectl describe pod POID_NAME 
![Retrieve pods](./screenshots/19-kubectl-describe-pod_Part1_01.png)
![Retrieve pods](./screenshots/19-kubectl-describe-pod_Part1_02.png)
![Retrieve pods](./screenshots/20-kubectl-describe-pod_Part2_01.png)
![Retrieve pods](./screenshots/20-kubectl-describe-pod_Part2_02.png)
# Create Service
- kubectl apply -f 04-service.yaml
![Apply the service](./screenshots/21-kubectl-apply-f-04-service-yaml.png)
- kubectl get service web
![Verify service](./screenshots/22-kubectl-get-service-web.png)
- kubectl get endpoints web
![Verifying the service](./screenshots/23-kubectl-get-endpoints-web.png)
# Port-Forwarding
- kubectl port-forward service/web 8080:80
![Port-forwarding](./screenshots/24-kubectl-port-forwarding.png)
- curl http://localhost:8080
![Test the application](./screenshots/25-curl-http-localhost.png)
# Scale the Application
- kubectl scale deployment/web --replica=3
![Scale up replicas](./screenshots/26-kubectl-scale-replicas.png)
- kubectl get pods -l app=web
![Inspest pods](./screenshots/27-kubectl-get-pods-l-app-web.png)
- kubectl scale deployment/web --replica=2
![Scale down replicas](./screenshots/28-kubectl-scale-replicas-down.png)
- kubectl rollout status deployment/web
![Verify replicas](./screenshots/29-kubectl-rollout-deployment.png)
# Clean up the Lab
- kubectl delete namespace day21
![Delete practice namespace](./screenshots/30-kubectl-delete-namespace.png)
- kubectl get namespaces
![Verify the removal](./screenshots/31-kubectl-get-namespaces.png)
- kubectl config set-context --current  --namespace=default
![Set namespace default](./screenshots/32-kubectl-namespace-default.png)
