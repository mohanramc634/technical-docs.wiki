kagent installation
### # kagent Helm chart Custom Resource Definitions (CRDs)
```
helm install kagent-crds oci://ghcr.io/kagent-dev/kagent/helm/kagent-crds \
  --namespace kagent \
  --version 0.7.7 \
  --create-namespace
```
### # helm installation
```
helm install kagent oci://ghcr.io/kagent-dev/kagent/helm/kagent \
--namespace kagent \
--version 0.7.7 \
--set providers.default=openAI \
--set providers.openAI.apiKey=$OPENAI_API_KEY
```


<img width="1152" height="678" alt="image" src="https://github.com/user-attachments/assets/d3d55d6e-70ed-4bcd-a554-68ea712aeaaf" />

<img width="1146" height="651" alt="image" src="https://github.com/user-attachments/assets/890a38e5-d84a-4cd7-a676-af5ea7623c72" />

