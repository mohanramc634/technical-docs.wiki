kagent installation
### # kagent Helm chart Custom Resource Definitions (CRDs)
```
helm install kagent-crds oci://ghcr.io/kagent-dev/kagent/helm/kagent-crds \
  --namespace kagent \
  --version 0.7.7 \
  --create-namespace
```
### helm installation
```
helm install kagent oci://ghcr.io/kagent-dev/kagent/helm/kagent \
--namespace kagent \
--version 0.7.7 \
--set providers.default=openAI \
--set providers.openAI.apiKey=$OPENAI_API_KEY
```

#minimal

```
# Minimal values for a slim Kagent installation
# - Disables all agents
# - Keeps KMCP disabled
# - Keeps kagent-tools disabled

agents:
  argo-rollouts-agent:
    enabled: false
  cilium-debug-agent:
    enabled: false
  cilium-manager-agent:
    enabled: false
  cilium-policy-agent:
    enabled: false
  helm-agent:
    enabled: false
  istio-agent:
    enabled: false
  k8s-agent:
    enabled: false
  kgateway-agent:
    enabled: false
  observability-agent:
    enabled: false
  promql-agent:
    enabled: false

kmcp:
  enabled: false

kagent-tools:
  enabled: false

tools:
  grafana-mcp:
    enabled: false
  querydoc:
    enabled: false
```

### model config

```
apiVersion: kagent.dev/v1alpha2
kind: ModelConfig
metadata:
  name: default-model-config
  namespace: kagent
  labels:
    app.kubernetes.io/managed-by: Helm
  annotations:
    meta.helm.sh/release-name: kagent
    meta.helm.sh/release-namespace: kagent
spec:
  # TODO: Fill in the name of the secret you created (kagent-openai)
  apiKeySecret: kagent-openai
  # TODO: Fill in the key name from the secret (OPENAI_API_KEY)
  apiKeySecretKey: OPENAI_API_KEY
  model: "openai/gpt-4.1-mini"
  provider: OpenAI
  openAI:
    # TODO: Fill in the base URL from $OPENAI_API_BASE environment variable
    baseUrl: "https://api.openai.com/v1"      
```
# anthpropic modelconfig

```
# Minimal values for a slim Kagent installation
# - Disables all agents
# - Keeps KMCP disabled
# - Keeps kagent-tools disabled

agents:
  argo-rollouts-agent:
    enabled: false
  cilium-debug-agent:
    enabled: false
  cilium-manager-agent:
    enabled: false
  cilium-policy-agent:
    enabled: false
  helm-agent:
    enabled: false
  istio-agent:
    enabled: false
  k8s-agent:
    enabled: false
  kgateway-agent:
    enabled: false
  observability-agent:
    enabled: false
  promql-agent:
    enabled: false

kmcp:
  enabled: false

kagent-tools:
  enabled: false

tools:
  grafana-mcp:
    enabled: false
  querydoc:
    enabled: false
```
#Enable few tools

```
agents:
  argo-rollouts-agent:
    enabled: false
  cilium-debug-agent:
    enabled: false
  cilium-manager-agent:
    enabled: false
  cilium-policy-agent:
    enabled: false
  helm-agent:
    enabled: false
  istio-agent:
    enabled: false
  k8s-agent:
    enabled: false
  kgateway-agent:
    enabled: false
  observability-agent:
    enabled: false
  promql-agent:
    enabled: false

kmcp:
  enabled: false

kagent-tools:
  enabled: true

tools:
  grafana-mcp:
    enabled: false
  querydoc:
    enabled: false

ui:
 service:
   type: NodePort
   ports:
    port: 8080
    targetPort: 8080
```
```
create secret
```
kubectl create secret generic kagent-openai --namespace=kagent --from-literal=OPENAI_API_KEY="$OPENAI_API_KEY"
```

`

<img width="1152" height="678" alt="image" src="https://github.com/user-attachments/assets/d3d55d6e-70ed-4bcd-a554-68ea712aeaaf" />

<img width="1146" height="651" alt="image" src="https://github.com/user-attachments/assets/890a38e5-d84a-4cd7-a676-af5ea7623c72" />

