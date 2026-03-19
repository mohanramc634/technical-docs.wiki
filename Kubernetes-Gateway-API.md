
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
  name: istio-class
spec:
  controllerName: istio.io/gateway-controller
EOF
```

### Create a gateway
```
cat <<EOF |kubectl apply -f-
# gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: my-gateway
  namespace: gateway
spec:
  gatewayClassName: istio-class   # Use the GatewayClass from your controller
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: Same          # Only routes from this namespace
EOF
```
```
<html>
<body>
<!--StartFragment-->
Value | Meaning
-- | --
Same | Only Routes in the same namespace as the Gateway can attach to this listener
All | Routes from any namespace in the cluster can attach
Selector | Only Routes from namespaces matching a label selector can attach

<!--EndFragment-->
</body>
</html>
```
### verify its running
 kubectl get gateway.gateway.networking.k8s.io/my-gateway