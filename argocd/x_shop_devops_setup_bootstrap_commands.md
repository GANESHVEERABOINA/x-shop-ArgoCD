# X-Shop: ArgoCD & Monitoring Setup Runbook

Ee file lo mee `x-shop` project kosam **Helm verification, ArgoCD install, GitOps App sync, mariyu Prometheus + Grafana (`kube-prometheus-stack`)** setup commands anni order lo unnayi.

---

## 1. Pre-Flight: Helm Chart Verify & Git Push (`x-shop-ArgoCD`)

Cluster lo apply chese mundu mee `chart/` files lo syntax errors levani confirm chesukoni, `x-shop-argocd.yaml` changes ni GitHub ki push cheyyandi.

```bash
# Helm chart syntax & template rendering check
helm lint ./chart
helm template admin ./chart -f ./chart/admin-values.yaml
helm template backend ./chart -f ./chart/backend-values.yaml
helm template frontend ./chart -f ./chart/frontend-values.yaml

# Updated ArgoCD manifest & Chart.yaml changes ni push cheyyandi
git add .
git commit -m "fix: update ArgoCD repoURL and Chart.yaml description"
git push origin main
```

---

## 2. Install ArgoCD (One-Time Cluster Bootstrap)

Official `argo/argo-cd` Helm chart lo `ApplicationSet` controller by default built-in ga ne vastundhi.

```bash
# Add Argo Helm repo & update
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

# Install ArgoCD in 'argocd' namespace
helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  --create-namespace

# Check all ArgoCD pods are Running
kubectl get pods -n argocd
```

### ArgoCD UI Access & Login

```bash
# Initial 'admin' password retrieve cheyyadaniki
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo

# Port-forward to access UI at https://localhost:8080 (Username: admin)
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

---

## 3. Connect X-Shop Apps to ArgoCD (GitOps Sync)

ArgoCD pods anni `Running` loki vachaka, mee `ApplicationSet` (`admin`, `backend`, `frontend`) mariyu `ingress` Application ni apply cheyyandi.

```bash
# Apply ArgoCD ApplicationSet & Ingress Application
kubectl apply -f argocd/x-shop-argocd.yaml

# Verify Applications status (Synced & Healthy undali)
kubectl get applications -n argocd

# Verify deployed pods & ingress in 'dev' namespace
kubectl get pods,svc,ingress -n dev
```

*(Note: Backend pods ki kavalsina DB/API secrets kosam Vault teesesi normal Kubernetes Secret use chestunnaru kaabatti, `dev` namespace lo secret create cheyyadam marchipokandi.)*

---

## 4. Install Prometheus & Grafana (`kube-prometheus-stack`)

K3s lo control plane components (`etcd`, `scheduler`, `controller-manager`, `kube-proxy`) default ga expose avvavu kaabatti, false alerts raakunda aa 4 flags disable chesi install cheyyandi.

```bash
# Add Prometheus Community Helm repo & update
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install kube-prometheus-stack in 'monitoring' namespace
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set kubeEtcd.enabled=false \
  --set kubeControllerManager.enabled=false \
  --set kubeScheduler.enabled=false \
  --set kubeProxy.enabled=false

# Check all monitoring pods are Running
kubectl get pods -n monitoring
```

### Grafana & Prometheus UI Access

```bash
# Grafana 'admin' password retrieve cheyyadaniki
kubectl -n monitoring get secret monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo

# Grafana UI (http://localhost:3000 | Username: admin)
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80

# Prometheus UI (http://localhost:9090)
kubectl port-forward svc/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090
```

---

## 5. GitOps Self-Heal & Troubleshooting Verification

Interview demo & confidence kosam setup ayyaka ee quick checks run cheyyandi:

```bash
# 1. Self-Heal test: Manual ga replica count change cheyyandi (ArgoCD automatic ga 3 ki reset chestundhi)
kubectl scale deployment admin --replicas=1 -n dev
kubectl get pods -n dev -w

# 2. Pod errors / logs debug cheyyadaniki
kubectl describe pod <pod-name> -n dev
kubectl logs <pod-name> -n dev

# 3. Local Jenkins machine lo Docker disk space cleanup
docker image prune -f
```