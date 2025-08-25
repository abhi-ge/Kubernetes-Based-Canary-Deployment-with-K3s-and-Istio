# 🚀 Kubernetes-Based Canary Deployment with K3s/Minikube and Istio  

This project demonstrates *modern canary deployments* using *Istio traffic splitting* on a *local Kubernetes cluster* (Minikube, though steps are similar for K3s).  

---

## 📌 Objective  
- Deploy an application (go-demo-7) with *two versions*:  
  - v0.0.1 (primary/stable)  
  - v0.0.2 (canary)  
- Gradually shift traffic from *stable → canary* using Istio’s *VirtualService* traffic splitting.  
- Promote canary to primary once stable.  

---

## 🔧 Prerequisites  
- Ubuntu Linux  
- Docker (driver for Minikube)  
- Minikube  
- kubectl  
- curl  
- Istio CLI (istioctl)  
- (Optional) [kubens](https://github.com/ahmetb/kubectx)  

---

## ⚙ Setup  

### 1. Install Istio CLI  
```bash
wget https://github.com/istio/istio/releases/download/1.21.1/istio-1.21.1-linux-amd64.tar.gz
tar -xvf istio-1.21.1-linux-amd64.tar.gz && mv istio-1.21.1 istio
export PATH=$PATH:$(pwd)/istio/bin
istioctl version

2. Start Minikube
sudo minikube start --driver=docker --force
kubectl get nodes

3. Install Istio (demo profile)
istioctl install --set profile=demo -y
kubectl get pods -n istio-system


Deployment Steps
1. Deploy Application v0.0.1
kubectl create ns go-demo-7
kubectl label ns go-demo-7 istio-injection=enabled
kubens go-demo-7

kubectl apply -f gateway/ --recursive
kubectl get pods

2. Access via Istio Ingress
export INGRESS_PORT=$(kubectl -n istio-system get svc istio-ingressgateway \
  -o jsonpath='{.spec.ports[?(@.name=="http2")].nodePort}')
export MINIKUBE_IP=$(minikube ip)
export INGRESS_HOST=$MINIKUBE_IP:$INGRESS_PORT

curl -s -H "Host: go-demo-7.acme.com" http://$INGRESS_HOST/version

3. Deploy Canary (v0.0.2)
kubectl apply -f split/excercise/app-0-0-2-canary.yaml
kubectl get pods

4. Traffic Splitting
# Create primary + canary services
kubectl apply -f split/excercise/host20.yaml

# Split traffic
kubectl apply -f split/excercise/split40.yaml   # 40% canary
kubectl apply -f split/excercise/split60.yaml   # 60% canary

for i in {1..10}; do
  curl -s -H "Host: go-demo-7.acme.com" http://$INGRESS_HOST/version
  echo
done

5. Promote Canary → Stable
# Upgrade primary to v0.0.2
kubectl apply -f split/excercise/app-0-0-2.yaml
kubectl rollout status deployment go-demo-7-primary

# Route 100% traffic to primary, scale down canary
kubectl apply -f split/excercise/split100.yaml

🧹 Cleanup
kubectl delete ns go-demo-7
istioctl uninstall --purge -y
kubectl delete ns istio-system
sudo minikube stop && sudo minikube delete

✅ Outcome

Canary version (v0.0.2) is gradually released and promoted to primary.

Traffic is controlled via Istio VirtualService & DestinationRule.

Demonstrates safe progressive delivery in Kubernetes.