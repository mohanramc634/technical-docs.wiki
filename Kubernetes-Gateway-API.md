
### Gateway api
```
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.5.0/standard-install.yaml

```

### List all installed Gateway API CRDs
```
kubectl get crds | grep gateway.networking.k8s.io
```

### Install Istio with Gateway API support

```
curl -L https://istio.io/downloadIstio | sh -
cd istio-*
export PATH=$PWD/bin:$PATH
istioctl install --set profile=minimal -y
```
###  Check that the controller created a GatewayClass

```
kubectl get gatewayclass
```

### create a  gatewayclass.yaml

Replace controller
```
cat <<EOF | kubectl apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: my-gateway-class
spec:
  controllerName: istio.io/gateway-controller
EOF
```
