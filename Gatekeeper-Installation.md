
### Add helm repo

```
helm repo add gatekeeper https://open-policy-agent.github.io/gatekeeper/charts
helm repo update
```
### create a  gatekeeper using helm

```
helm install gatekeeper/gatekeeper \
  --name-template=gatekeeper \
  --namespace gatekeeper-system \
  --create-namespace \
  --set replicas=1 \
  --set auditInterval=60
```

### Check all CRDs are registered
```
kubectl get crd | grep gatekeeper
```
### Check pods
```
kubectl get pods -n gatekeeper-system
```
### Check the validating webhook is configured
```
kubectl get validatingwebhookconfigurations
```