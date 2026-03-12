```
 helm repo add external-secrets https://charts.external-secrets.io
 helm repo update
```
### Install External Secrets Operator
```
 helm install external-secrets external-secrets/external-secrets     --namespace external-secrets     --create-namespace     --set installCRDs=true     --wait
 ```
 ### Get OIDC Issuer URL from AKS Cluster
```    
 AKS_OIDC_ISSUER="$(az aks show -n $AKS_CLUSTER_NAME -g $RG --query "oidcIssuerProfile.issuerUrl" -otsv)"
```
###Create Federated Identity Credential for the User Assigned Managed Identity
```
az identity federated-credential create --name "eso-federation" \
    --identity-name $IDENTITY_NAME \
    --resource-group $RG \
    --issuer $AKS_OIDC_ISSUER \
    --subject system:serviceaccount:${APP_NAMESPACE}:${SA_NAME} \
    --audience api://AzureADTokenExchange
```
###Create Kubernetes Service Account with annotation for Azure Workload Identity
```
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: eso
  namespace: external-secrets
  annotations:
    azure.workload.identity/client-id: 4531844b-734e-4617-8aa6-e91eb37e6441
EOF
```