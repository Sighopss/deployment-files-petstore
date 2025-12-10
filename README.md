# Kubernetes Deployment Files

This directory contains all Kubernetes manifests for deploying the Algonquin Pet Store application.

## Directory Structure

```
deployment-files/
├── namespace.yaml              # Namespace definition
├── configmaps/
│   └── app-config.yaml         # Application configuration
├── secrets/
│   └── app-secrets.yaml        # Sensitive configuration
├── mongodb/
│   └── mongodb-statefulset.yaml # MongoDB StatefulSet
└── services/
    ├── product-service.yaml    # Product Service deployment
    ├── order-service.yaml      # Order Service deployment
    ├── store-front.yaml        # Store Front deployment
    ├── store-admin.yaml        # Store Admin deployment
    └── makeline-service.yaml   # Makeline Service deployment
```

## Deployment Order

1. **Namespace**: Creates the `pet-store` namespace
2. **ConfigMaps & Secrets**: Application configuration
3. **MongoDB**: Database (StatefulSet)
4. **Backend Services**: Product-Service, Order-Service
5. **Frontend Services**: Store-Front, Store-Admin
6. **Worker Service**: Makeline-Service

## Before Deployment

1. **Update Docker image references (if needed):**
   - Currently configured with `trevorkutto` as Docker Hub username
   - If you need to change it, replace `trevorkutto` in all service YAML files
   - Example: `image: trevorkutto/product-service:latest`

2. **Update Secrets:**
   - Edit `secrets/app-secrets.yaml` with your MongoDB credentials
   - Use `kubectl create secret` for production deployments

3. **Verify ConfigMaps:**
   - Check `configmaps/app-config.yaml` matches your environment

## Deployment Commands

### Full Deployment
```bash
kubectl apply -f deployment-files/
```

### Step-by-Step Deployment
```bash
# 1. Create namespace
kubectl apply -f deployment-files/namespace.yaml

# 2. Create ConfigMaps and Secrets
kubectl apply -f deployment-files/configmaps/
kubectl apply -f deployment-files/secrets/

# 3. Deploy MongoDB
kubectl apply -f deployment-files/mongodb/

# 4. Wait for MongoDB to be ready
kubectl wait --for=condition=ready pod -l app=mongodb -n pet-store --timeout=300s

# 5. Deploy backend services
kubectl apply -f deployment-files/services/product-service.yaml
kubectl apply -f deployment-files/services/order-service.yaml

# 6. Deploy frontend services
kubectl apply -f deployment-files/services/store-front.yaml
kubectl apply -f deployment-files/services/store-admin.yaml

# 7. Deploy worker service
kubectl apply -f deployment-files/services/makeline-service.yaml
```

## Verification

```bash
# Check all pods
kubectl get pods -n pet-store

# Check all services
kubectl get services -n pet-store

# Check StatefulSet
kubectl get statefulset -n pet-store

# View logs
kubectl logs -f <pod-name> -n pet-store
```

## Troubleshooting

1. **Pods not starting:**
   - Check pod logs: `kubectl logs <pod-name> -n pet-store`
   - Check pod events: `kubectl describe pod <pod-name> -n pet-store`

2. **MongoDB connection issues:**
   - Verify MongoDB is running: `kubectl get pods -l app=mongodb -n pet-store`
   - Check MongoDB logs: `kubectl logs -l app=mongodb -n pet-store`

3. **Service not accessible:**
   - Check service endpoints: `kubectl get endpoints -n pet-store`
   - Verify service selector matches pod labels

4. **Image pull errors:**
   - Verify Docker image exists: `docker pull <image-name>`
   - Check image pull secrets if using private registry

## Cleanup

To remove all resources:

```bash
kubectl delete -f deployment-files/
```

Or delete the entire namespace:

```bash
kubectl delete namespace pet-store
```

