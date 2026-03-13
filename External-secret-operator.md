### Add external secrets repository
```
 helm repo add external-secrets https://charts.external-secrets.io
 helm repo update
```
### Install External Secrets Operator
```
 helm install external-secrets external-secrets/external-secrets --namespace external-secrets --create-namespace --set installCRDs=true --wait
 ```
 ### Get OIDC Issuer URL from AKS Cluster
```    
 AKS_OIDC_ISSUER="$(az aks show -n $AKS_CLUSTER_NAME -g $RG --query "oidcIssuerProfile.issuerUrl" -otsv)"
```
### Create Federated Identity Credential for the User Assigned Managed Identity
```
az identity federated-credential create --name "eso-federation" \
    --identity-name $IDENTITY_NAME \
    --resource-group $RG \
    --issuer $AKS_OIDC_ISSUER \
    --subject system:serviceaccount:${APP_NAMESPACE}:${SA_NAME} \
    --audience api://AzureADTokenExchange
```
### Create Kubernetes Service Account with annotation for Azure Workload Identity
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

### Create External Secret Store referencing Azure Key Vault
```
cat <<EOF | kubectl apply -f -
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: azure-kv-store
  namespace: external-secrets
spec:
  provider:
    azurekv:
      authType: WorkloadIdentity
      # The URL of your Key Vault (found on the KV Overview page)
      vaultUrl: "https://eso-db-key.vault.azure.net/"
      # References the SA created above
      serviceAccountRef:
        name: eso
EOF

```
```
cat <<EOF | kubectl apply -f -
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: azure-keyvault-store
spec:
  provider:
    azurekv:
      authType: WorkloadIdentity
      vaultUrl: "https://eso-db-key.vault.azure.net/"
      tenantId: 30fe8ff1-adc6-444d-ba94-1238894df42c
      serviceAccountRef:
        name: eso
        namespace: external-secrets
EOF
```
### Secret store creation using service principal

```
kubectl create secret  azure-store-spn-secret --from-literal=ClientID=5fa75bfb-c87c-4e87-ac65-0956c9b324a4 --from-literal=ClientSecret=~848Q~acO1.Sfh6nx4TfFF.A3q1a-I~XTYgk9dps

cat <<EOF | kubectl apply -f -
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: azure-store-spn-secret
spec:
  provider:
    azurekv:
      # Azure tenant ID, see: https://docs.microsoft.com/en-us/azure/active-directory/fundamentals/active-directory-how-to-find-tenant
      tenantId: "30fe8ff1-adc6-444d-ba94-1238894df42c"
      # URL of your Key Vault instance, see: https://docs.microsoft.com/en-us/azure/key-vault/general/about-keys-secrets-certificates
      vaultUrl: "https://eso-db-key.vault.azure.net/"
      authSecretRef:
        # Reference to Kubernetes Secret name containing the Service Principal client ID under the key `ClientID`
        clientId:
          name: azure-secret-spn
          key: ClientID
        # Reference to Kubernetes Secret name containing the Service Principal client secret under the key `ClientSecret`
        clientSecret:
          name: azure-secret-spn
          key: ClientSecret
EOF
```
### check the status of the ClusterSecretStore

<img width="622" height="80" alt="image" src="https://github.com/user-attachments/assets/ca21fd57-c75b-46c2-a16d-7472582f8951" />


### Create an ExternalSecret to sync secrets from Key Vault into a Kubernetes Secret
```
kubectl create namespace demo-app

```
```
cat <<EOF | kubectl apply -f -
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: my-app-secrets
  namespace: demo-app
spec:
  refreshInterval: 1m        # How often to sync from Key Vault
  secretStoreRef:
    name: azure-keyvault-store
    kind: ClusterSecretStore
  target:
    name: my-app-secrets     # Name of the Kubernetes Secret to create
    creationPolicy: Owner
  data:
    - secretKey: db-password   # Key in the K8s Secret
      remoteRef:
        key: my-db-password    # Name of secret in Key Vault
    - secretKey: api-key
      remoteRef:
        key: my-api-key
EOF
```

export IDENTITY_OBJECT_ID= az identity show --name esocluster --resource-group kml_rg_main-bc4cdd585593430b --query principalId -o tsv

az role assignment list --assignee $IDENTITY_OBJECT_ID --scope $(az keyvault show --name eso-db-key --resource-group kml_rg_main-bc4cdd585593430b --query id -o tsv) -o table

root@DESKTOP-CGG7PF0:~# az role assignment create --assignee-object-id $IDENTITY_OBJECT_ID --assignee-principal-type ServicePrincipal \
>   --role "Key Vault Secrets User" \
 --scope>   --scope $(az keyvault show \
>     --name eso-db-key \
>     --resource-group kml_rg_main-bc4cdd585593430b \
>     --query id -o tsv)