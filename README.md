# Microservices Kubernetes Deployment

This repository contains the Kubernetes manifests to deploy a microservices application using Minikube. The application consists of User, Product, Order, and Gateway services.

## Prerequisites
- Docker
- Minikube
- kubectl

## Setup Instructions

### 1. Start Minikube
First, initialize and start Minikube:
```bash
minikube start
```

### 2. Enable Ingress Controller (Bonus Task)
To use the Ingress routing, enable the Minikube ingress addon:
```bash
minikube addons enable ingress
```

### 3. Build Docker Images
Since we are using local images, point your terminal to use Minikube's Docker daemon, then build the images:
```bash
# On Windows PowerShell:
& minikube -p minikube docker-env --shell powershell | Invoke-Expression

# Build images for each service
cd Microservices/user-service && docker build -t user-service:v1 . && cd ../..
cd Microservices/product-service && docker build -t product-service:v1 . && cd ../..
cd Microservices/order-service && docker build -t order-service:v1 . && cd ../..
cd Microservices/gateway-service && docker build -t gateway-service:v1 . && cd ../..
```

### 4. Deploy the Application
Apply the Kubernetes manifests in the following order:

**Deployments:**
```bash
kubectl apply -f deployments/user-service.yaml
kubectl apply -f deployments/product-service.yaml
kubectl apply -f deployments/order-service.yaml
kubectl apply -f deployments/gateway-service.yaml
```

**Services:**
```bash
kubectl apply -f services/user-service.yaml
kubectl apply -f services/product-service.yaml
kubectl apply -f services/order-service.yaml
kubectl apply -f services/gateway-service.yaml
```

**Ingress:**
```bash
kubectl apply -f ingress/ingress.yaml
```

### 5. Verify the Deployment
Check if all pods are running successfully:
```bash
kubectl get pods
```

![Running Pods](ss/pods.png)

Verify inter-service communication by inspecting the Gateway Service logs:
```bash
# Obtain the gateway pod name from the previous command output
kubectl logs <gateway-pod-name>
```

![Service Logs](ss/logs.png)

### 6. Service Validation
Service connectivity can be validated via port-forwarding or through the Ingress controller.

**Option A: Port Forwarding**
```bash
kubectl port-forward svc/gateway-service 3003:3003
```
Test endpoints:
- http://localhost:3003/api/users 
  ![User Service Test](ss/user-service-test.png)
- http://localhost:3003/api/products 
  ![Product Service Test](ss/product-service-test.png)
- http://localhost:3003/api/orders 
  ![Order Service Test](ss/order-service-test.png)

**Option B: Ingress Routing (Bonus Task)**
Due to network isolation in Docker Desktop on Windows, the internal Minikube IP is not directly routable. Establish a tunnel in a dedicated terminal session:
```bash
minikube tunnel
```
Execute the following `Invoke-WebRequest` commands to validate Ingress routing. Passing the `Host` header directly circumvents the need for modifications to the system `hosts` file.

- **User Service**:
  ```powershell
  Invoke-WebRequest -Uri "http://127.0.0.1/api/users" -Headers @{Host="microservices.local"}
  ```
  ![User Service Ingress Test](ss/ingress-user-service.png)

- **Product Service**:
  ```powershell
  Invoke-WebRequest -Uri "http://127.0.0.1/api/products" -Headers @{Host="microservices.local"}
  ```
  ![Product Service Ingress Test](ss/ingress-product-service.png)

- **Order Service**:
  > **Note:** The orders array initializes as empty. A POST request must be sent to populate the data structure prior to validating the GET endpoint.
  ```powershell
  Invoke-WebRequest -Uri "http://127.0.0.1/api/orders" -Headers @{Host="microservices.local"}
  ```
  ![Order Service Ingress Test](ss/ingress-order-service.png)

- **Gateway Service (Root)**:
  ```powershell
  Invoke-WebRequest -Uri "http://127.0.0.1/health" -Headers @{Host="microservices.local"}
  ```
  ![Gateway Service Ingress Test](ss/ingress-gateway-service.png)

## Troubleshooting Tips
- **Pods are stuck in Pending/ImagePullBackOff**: Ensure you built the images inside the Minikube Docker daemon and that `imagePullPolicy: Never` is set in the deployments.
- **Connection Refused**: Ensure the services are exposing the correct target ports matching the container ports.
- **Ingress not routing**: Double-check if the ingress addon is enabled (`minikube addons list`) and that your host file is properly configured.
