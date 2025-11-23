# Helm Deep Dependencies Demo

## Purpose
Demonstrates Helm charts with deep dependency chains through chart dependencies.

## What It Demonstrates
- **Chart dependencies**: Multiple sub-charts with their own dependency trees
- **Complex deployments**: Database, cache, monitoring, logging, messaging
- **Deep Kubernetes resources**: Each chart creates multiple K8s objects
- **Helm ecosystem**: How charts create extensive dependency graphs

## Chart Dependencies Included

### postgresql (^13.2.0) - Bitnami
- **Why deep**: Database chart with StatefulSet, PVC, ConfigMaps, Secrets, Services
- **Transitive deps**: Depends on Bitnami common chart
- **Resources**: Creates 10-20+ Kubernetes objects

### redis (^18.4.0) - Bitnami
- **Why deep**: Cache chart with master/replica setup, sentinel, metrics
- **Transitive deps**: Depends on Bitnami common chart
- **Resources**: Creates 15-25+ Kubernetes objects

### ingress-nginx (^4.9.0) - Kubernetes
- **Why deep**: Ingress controller with admission webhooks, CRDs, RBAC
- **Transitive deps**: Depends on various K8s components
- **Resources**: Creates 20-30+ Kubernetes objects (Deployment, Service, CRDs, RBAC)

### kube-prometheus-stack (^55.5.0) - Prometheus Community
- **Why deep**: Full monitoring stack with Prometheus, Grafana, AlertManager, exporters
- **Transitive deps**: 
  - grafana chart
  - prometheus-operator chart
  - kube-state-metrics chart
  - prometheus-node-exporter chart
- **Resources**: Creates 50-100+ Kubernetes objects
- **Note**: This is one of the deepest Helm dependency chains available

### elasticsearch (^19.16.0) - Bitnami
- **Why deep**: Search/analytics engine with master/data/coordinating nodes
- **Transitive deps**: Depends on Bitnami common chart
- **Resources**: Creates 30-40+ Kubernetes objects

### kafka (^26.8.0) - Bitnami
- **Why deep**: Event streaming platform with ZooKeeper, brokers, metrics
- **Transitive deps**: Includes ZooKeeper sub-chart
- **Resources**: Creates 25-35+ Kubernetes objects

### cert-manager (^1.13.0) - Jetstack
- **Why deep**: TLS certificate management with CRDs, webhooks, controllers
- **Transitive deps**: Multiple controller deployments
- **Resources**: Creates 30-40+ Kubernetes objects (CRDs, webhooks, RBAC)

## Expected SBOM Characteristics
- **Total dependencies**: 10-15 direct chart dependencies, 20-30+ transitive
- **Dependency depth**: 3-5 levels of chart dependencies
- **Ecosystems detected**: Helm
- **Kubernetes objects**: 200-400+ total K8s resources when fully deployed
- **Container images**: 15-25+ unique Docker images across all charts
- **License variety**: Mix of Apache-2.0, MIT (for charts themselves)

## Dependency Chain Example
```
helm-deep-deps-demo
├── kube-prometheus-stack (55.5.0)
│   ├── grafana (7.0.0)
│   │   └── common (2.13.0)
│   ├── prometheus-operator (...)
│   │   └── common (...)
│   ├── kube-state-metrics (...)
│   └── prometheus-node-exporter (...)
├── postgresql (13.2.0)
│   └── common (2.13.0)
├── redis (18.4.0)
│   └── common (2.13.0)
├── elasticsearch (19.16.0)
│   └── common (2.13.0)
├── kafka (26.8.0)
│   ├── common (2.13.0)
│   └── zookeeper (12.3.0)
│       └── common (2.13.0)
├── ingress-nginx (4.9.0)
└── cert-manager (1.13.0)
```

## Chart Structure
- `Chart.yaml`: Chart metadata and dependencies
- `values.yaml`: Default configuration values
- `templates/`: Kubernetes resource templates (not included in this minimal demo)

## Usage with GitHub Dependency Graph
1. Push this repository to GitHub
2. Enable Dependency Graph in repository settings (Settings → Security & analysis)
3. GitHub will automatically parse `Chart.yaml` dependencies
4. Analyze with SBOM Play to see the Helm chart dependency tree

## Testing Notes
- Helm charts can have multiple levels of dependencies (charts depending on charts)
- Bitnami charts commonly depend on the `common` library chart
- The `kube-prometheus-stack` is particularly deep (4-5 levels)
- GitHub Dependency Graph tracks chart dependencies from repositories
- Actual Kubernetes deployment would require a cluster
- Chart dependencies are resolved using `helm dependency update`
- Repository URLs point to real Helm chart repositories

## Real-World Use Case
This pattern is common for:
- Full-stack application deployments on Kubernetes
- Platform engineering baseline installations
- SaaS product infrastructure
- Microservices environments with shared infrastructure

## Deployment Command (for reference)
```bash
# Add repositories
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo add jetstack https://charts.jetstack.io
helm repo update

# Update dependencies
helm dependency update

# Install (requires Kubernetes cluster)
helm install my-app . --namespace demo --create-namespace
```

