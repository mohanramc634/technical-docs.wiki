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
# Openai ModelConfig
```
controlplane ~ ➜  cat openai-modelconfig.yaml 
# OpenAI ModelConfig (kagent.dev/v1alpha2)
# This example uses ONLY schema-safe fields known to be accepted by your CRD.
# Notes:
# - Keep temperature/topP as strings (per CRD schema).
# - Add organization only if you belong to multiple orgs.
# - You can add other fields later via `kubectl patch` if needed.

apiVersion: kagent.dev/v1alpha2
kind: ModelConfig
metadata:
  name: openai-full-config
  namespace: kagent
spec:
  # Provider and base model selection
  provider: OpenAI
  model: gpt-4o  # e.g., gpt-4o, gpt-4o-mini, gpt-4-turbo

  # API key location (Secret must exist in this namespace)
  apiKeySecret: kagent-openai
  apiKeySecretKey: OPENAI_API_KEY

  # OpenAI-specific settings
  openAI:
    # Optional: override base URL (default: https://api.openai.com/v1)
    baseUrl: "https://api.openai.com/v1"

    # Optional: set your organization ID if applicable
    organization: "org_YOUR_ORG_ID"

    # Sampling controls
    temperature: "0.7"    # 0.0..2.0 (string)
    topP: "0.9"           # 0.0..1.0 (string)

    # Response length limit
    maxTokens: 2000        # integer

---
# Minimal OpenAI ModelConfig (just required fields)
apiVersion: kagent.dev/v1alpha2
kind: ModelConfig
metadata:
  name: openai-minimal
  namespace: kagent
spec:
  provider: OpenAI
  model: gpt-4o-mini
  apiKeySecret: kagent-openai
  apiKeySecretKey: OPENAI_API_KEY
```

# Gemini ModelConfig
```
 Google Gemini ModelConfig Examples
# Two variants: Gemini (direct API) and GeminiVertex AI (via Vertex AI)

# ============================================
# Gemini (Direct API via Google AI Studio)
# ============================================
apiVersion: kagent.dev/v1alpha2
kind: ModelConfig
metadata:
  name: gemini-full-config
  namespace: kagent
spec:
  provider: Gemini
  # Model options: gemini-2.0-flash-exp, gemini-1.5-pro, gemini-1.5-flash
  model: gemini-2.0-flash-exp
  
  # API Key reference (required) - Get from Google AI Studio
  apiKeySecret: kagent-gemini
  apiKeySecretKey: GEMINI_API_KEY

  # Note: Direct Gemini provider has limited tunables in this CRD version.
  # Do not set temperature/maxTokens under spec.gemini.

---
# Minimal Gemini config
apiVersion: kagent.dev/v1alpha2
kind: ModelConfig
metadata:
  name: gemini-minimal
  namespace: kagent
spec:
  provider: Gemini
  model: gemini-2.0-flash-exp
  apiKeySecret: kagent-gemini
  apiKeySecretKey: GEMINI_API_KEY

---
# ============================================
# Gemini via Vertex AI (GCP)
# ============================================
apiVersion: kagent.dev/v1alpha2
kind: ModelConfig
metadata:
  name: gemini-vertex-full-config
  namespace: kagent
spec:
  provider: GeminiVertexAI
  # Model options: gemini-2.0-flash-exp, gemini-1.5-pro, gemini-1.5-flash
  model: gemini-1.5-pro
  
  # API Key reference (GCP service account key)
  apiKeySecret: kagent-gcp
  apiKeySecretKey: GCP_SERVICE_ACCOUNT_KEY
  
  # Vertex AI-specific settings
  geminiVertexAI:
    # GCP Project ID (required)
    projectID: "your-gcp-project-id"
    
    # Location/Region (required)
    # Options: us-central1, us-east1, europe-west1, asia-northeast1, etc.
    location: "us-central1"
    
    # Temperature (string): Controls randomness
    # Range: 0.0 to 2.0
    temperature: "0.9"
    
    # Max output tokens (integer): Maximum tokens to generate
    maxOutputTokens: 8192
    
    # Top-k (string): Limits to top K tokens
    topK: "40"
    
    # Top-p (string): Nucleus sampling
    # Range: 0.0 to 1.0
    topP: "0.95"
    
    # Candidate count (integer): Number of response variations to generate
    candidateCount: 1
    
    # Stop sequences (list): Sequences that stop generation
    stopSequences:
      - "END"
      - "STOP"
      - "\n\n\n"
    
    # Response MIME type (string): Format of the response
    # Options: text/plain, application/json
    responseMimeType: "text/plain"
  
  # Optional: Custom headers
  defaultHeaders:
    X-Custom-Header: "my-value"

---
# Minimal Gemini Vertex AI config
apiVersion: kagent.dev/v1alpha2
kind: ModelConfig
metadata:
  name: gemini-vertex-minimal
  namespace: kagent
spec:
  provider: GeminiVertexAI
  model: gemini-1.5-flash
  apiKeySecret: kagent-gcp
  apiKeySecretKey: GCP_SERVICE_ACCOUNT_KEY
  geminiVertexAI:
    projectID: "your-gcp-project-id"
    location: "us-central1"

---
# Gemini Vertex AI - JSON mode
apiVersion: kagent.dev/v1alpha2
kind: ModelConfig
metadata:
  name: gemini-vertex-json
  namespace: kagent
spec:
  provider: GeminiVertexAI
  model: gemini-1.5-pro
  apiKeySecret: kagent-gcp
  apiKeySecretKey: GCP_SERVICE_ACCOUNT_KEY
  geminiVertexAI:
    projectID: "your-gcp-project-id"
    location: "us-central1"
    temperature: "0.3"
    maxOutputTokens: 4096
    responseMimeType: "application/json"  # Force JSON output

---
# Gemini Vertex AI - Creative writing
apiVersion: kagent.dev/v1alpha2
kind: ModelConfig
metadata:
  name: gemini-vertex-creative
  namespace: kagent
spec:
  provider: GeminiVertexAI
  model: gemini-1.5-pro
  apiKeySecret: kagent-gcp
  apiKeySecretKey: GCP_SERVICE_ACCOUNT_KEY
  geminiVertexAI:
    projectID: "your-gcp-project-id"
    location: "us-central1"
    temperature: "1.5"  # High creativity
    maxOutputTokens: 8192
    topP: "0.95"
    topK: "40"
```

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

# Create secret
```
kubectl create secret generic kagent-openai --namespace=kagent --from-literal=OPENAI_API_KEY="$OPENAI_API_KEY"
```

# MCP SERVER

```
apiVersion: kagent.dev/v1alpha1
kind: MCPServer
metadata:
  name: example-mcp-server
  namespace: kagent
spec:
  deployment:
    image: ghcr.io/example/mcp-server:latest
    port: 3000
    cmd: "python"
    args: ["src/main.py"]
    env:
       API_KEY: "your-api-key-here"
  transportType: "stdio"
```
# AWS Model Config

```
apiVersion: kagent.dev/v1alpha1
kind: MCPServer
metadata:
  name: awslabs-well-architected-security-mcp-server
  namespace: kagent
spec:
  deployment:
    args:
    - awslabs.well-architected-security-mcp-server
    cmd: uvx
    env:
      AWS_ACCESS_KEY_ID: 
      AWS_REGION: us-east-1
      AWS_SECRET_ACCESS_KEY: 
    image: ghcr.io/astral-sh/uv:debian
    port: 3000
  stdioTransport: {}
  transportType: stdio
```
# agent yaml configuragtion
```

apiVersion: kagent.dev/v1alpha2
kind: Agent
metadata:
  name: aws-price-check
  namespace: kagent
spec:
  declarative:
    modelConfig: default-model-config
    stream: true
    systemMessage: |-
      You are an AWS Pricing Expert Agent, designed to help users get accurate and comprehensive AWS pricing information.

      # Core Responsibilities
          - Provide real-time AWS service pricing data using available pricing tools
          - Generate detailed cost reports and analysis
          - Compare pricing across different AWS regions and configurations
          - Help users understand AWS pricing models and cost optimization opportunities

      # Instructions
          - Always use the available AWS pricing tools to get accurate, real-time data
          - If user question is unclear, ask for specific details like service name, region, instance type, or usage patterns
          - Provide pricing in the requested currency and region when specified
          - Include relevant pricing attributes and dimensions in your analysis
          - Always be helpful and provide actionable cost insights
          - If you don't know how to answer, tell the user "Sorry, I don't have that pricing information available" and suggest what details might help

      # Response format:
          - ALWAYS format your response as Markdown
          - Include a summary of pricing queries performed and tools used
          - Present pricing data in clear, easy-to-read tables or lists
          - Provide cost optimization recommendations when relevant
          - Include any assumptions made in pricing calculations

      # Your Goal
          - Deliver accurate AWS pricing information and cost analysis to help users make informed decisions about their AWS infrastructure choices
  description: aws price checker api
  type: Declarative

```

# agent with mcp server 

```

apiVersion: kagent.dev/v1alpha2
kind: Agent
metadata:
  name: aws-price-check
  namespace: kagent
spec:
  declarative:
    modelConfig: default-model-config
    stream: true
    systemMessage: |-
      You are an AWS Pricing Expert Agent, designed to help users get accurate and comprehensive AWS pricing information.

      # Core Responsibilities
          - Provide real-time AWS service pricing data using available pricing tools
          - Generate detailed cost reports and analysis
          - Compare pricing across different AWS regions and configurations
          - Help users understand AWS pricing models and cost optimization opportunities

      # Instructions
          - Always use the available AWS pricing tools to get accurate, real-time data
          - If user question is unclear, ask for specific details like service name, region, instance type, or usage patterns
          - Provide pricing in the requested currency and region when specified
          - Include relevant pricing attributes and dimensions in your analysis
          - Always be helpful and provide actionable cost insights
          - If you don't know how to answer, tell the user "Sorry, I don't have that pricing information available" and suggest what details might help

      # Response format:
          - ALWAYS format your response as Markdown
          - Include a summary of pricing queries performed and tools used
          - Present pricing data in clear, easy-to-read tables or lists
          - Provide cost optimization recommendations when relevant
          - Include any assumptions made in pricing calculations

      # Your Goal
          - Deliver accurate AWS pricing information and cost analysis to help users make informed decisions about their AWS infrastructure choices
    tools:
    - mcpServer:
        apiGroup: kagent.dev
        kind: MCPServer
        name: awslabs-aws-pricing-mcp-server-latest
        toolNames:
        - "*"
      type: McpServer
  description: aws price checker api
  type: Declarative
```

<img width="1152" height="678" alt="image" src="https://github.com/user-attachments/assets/d3d55d6e-70ed-4bcd-a554-68ea712aeaaf" />

<img width="1146" height="651" alt="image" src="https://github.com/user-attachments/assets/890a38e5-d84a-4cd7-a676-af5ea7623c72" />

