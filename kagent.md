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

### openai modelconfig

```
```
# Azure OpenAI ModelConfig Example
# All supported options for Azure OpenAI provider
apiVersion: kagent.dev/v1alpha2
kind: ModelConfig
metadata:
  name: azure-openai-full-config
  namespace: kagent
spec:
  provider: AzureOpenAI
  # Model is the Azure deployment name (not the base model name)
  model: gpt-4o  # This should match your Azure deployment name
  
  # API Key reference (required)
  apiKeySecret: kagent-azure-openai
  apiKeySecretKey: AZURE_OPENAI_API_KEY
  
  # Azure OpenAI-specific settings
  azureOpenAI:
    # Azure endpoint (required) - Your Azure OpenAI resource endpoint
    azureEndpoint: "https://YOUR-RESOURCE-NAME.openai.azure.com/"
    
    # API version (required) - Azure OpenAI API version
    # Common versions: 2024-02-15-preview, 2023-12-01-preview, 2023-05-15
    apiVersion: "2024-02-15-preview"
    
    # Azure deployment (optional) - if different from spec.model
    # Useful when you want to reference a logical name but use a different deployment
    azureDeployment: "gpt-4o-deployment"
    
    # Azure AD Token (optional) - for Azure AD authentication instead of API key
    # Leave empty if using API key authentication
    azureAdToken: ""
    
    # Temperature (string): Controls randomness
    # Range: 0.0 to 2.0
    temperature: "0.7"
    
    # Max tokens (integer): Maximum tokens to generate
    maxTokens: 2000
    
    # Top-p (string): Nucleus sampling
    # Range: 0.0 to 1.0
    topP: "0.9"
  
  # Optional: Custom headers
  defaultHeaders:
    X-Custom-Header: "my-value"

---
# Minimal Azure OpenAI config (API key auth)
apiVersion: kagent.dev/v1alpha2
kind: ModelConfig
metadata:
  name: azure-openai-minimal
  namespace: kagent
spec:
  provider: AzureOpenAI
  model: gpt-4o
  apiKeySecret: kagent-azure-openai
  apiKeySecretKey: AZURE_OPENAI_API_KEY
  azureOpenAI:
    azureEndpoint: "https://YOUR-RESOURCE-NAME.openai.azure.com/"
    apiVersion: "2024-02-15-preview"

---
```
```
# Azure OpenAI with Azure AD authentication
apiVersion: kagent.dev/v1alpha2
kind: ModelConfig
metadata:
  name: azure-openai-ad-auth
  namespace: kagent
spec:
  provider: AzureOpenAI
  model: gpt-4o
  azureOpenAI:
    azureEndpoint: "https://YOUR-RESOURCE-NAME.openai.azure.com/"
    apiVersion: "2024-02-15-preview"
    # Use Azure AD token instead of API key
    azureAdToken: "YOUR-AZURE-AD-TOKEN"
    temperature: "0.7"
    maxTokens: 2000

---
# Azure OpenAI for different deployments
apiVersion: kagent.dev/v1alpha2
kind: ModelConfig
metadata:
  name: azure-openai-gpt35
  namespace: kagent
spec:
  provider: AzureOpenAI
  model: gpt-35-turbo  # Your deployment name
  apiKeySecret: kagent-azure-openai
  apiKeySecretKey: AZURE_OPENAI_API_KEY
  azureOpenAI:
    azureEndpoint: "https://YOUR-RESOURCE-NAME.openai.azure.com/"
    apiVersion: "2024-02-15-preview"
    temperature: "0.5"
    maxTokens: 1000

```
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

