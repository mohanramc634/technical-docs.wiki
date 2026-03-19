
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
or
```
### nginx fabric
helm install ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric \
  --create-namespace -n nginx-gateway
```
or
### envoyproxy
```
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.3.0 \
  -n envoy-gateway-system --create-namespace
```

or
### trafeik
```
# Using Helm (Gateway API support is built-in)
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik \
  --set experimental.kubernetesGateway.enabled=true \
  -n c--create-namespace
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
`````

Same | Only Routes in the same namespace as the Gateway can attach to this listener
All | Routes from any namespace in the cluster can attach
Selector | Only Routes from namespaces matching a label selector can attach

`````
### verify its running
 kubectl get gateway.gateway.networking.k8s.io/my-gateway


```
cat <<EOF |kubectl apply -f -
# sample-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-app
  namespace: gateway
spec:
  replicas: 2
  selector:
    matchLabels:
      app: sample-app
  template:
    metadata:
      labels:
        app: sample-app
    spec:
      containers:
        - name: app
          image: hashicorp/http-echo:latest
          args:
            - "-text=Hello from Gateway API!"
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: sample-app
  namespace: gateway
spec:
  selector:
    app: sample-app
  ports:
    - port: 80
      targetPort: 5678
EOF
```

```
cat <<EOF |kubectl apply -f-
# httproute.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: sample-route
  namespace: gateway
spec:
  parentRefs:
    - name: my-gateway      # Reference the Gateway created in Step 6
  hostnames:
    - "ram.172.26.191.177.sslip.io"             # Match this hostname
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: sample-app      # Route to this Service
          port: 80
EOF
```
### Generate a self-signed certificate (for testing)

```
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=ram.172.26.191.177.sslip.io"

# Create the Kubernetes secret
kubectl create secret tls my-tls-secret --cert=tls.crt --key=tls.key
```

### Gateway for tls cert

```
cat <<EOF |kubectl apply -f-
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: my-gateway
spec:
  gatewayClassName: istio-class
  listeners:
    - name: http
      protocol: HTTP
      port: 80
    - name: https
      protocol: HTTPS
      port: 443
      tls:
        mode: Terminate
        certificateRefs:
          - name: my-tls-secret
      allowedRoutes:
        namespaces:
          from: Same
EOF
```

curl -v --cacert tls.crt https://ram.172.26.191.177.sslip.io

