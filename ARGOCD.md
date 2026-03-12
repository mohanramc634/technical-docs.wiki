Welcome to the technical-docs wiki!

# Install K3s cluster
`curl -sfL https://get.k3s.io | sh -s - --disable traefik`

### ## # Install Argo CD in the cluster:
`kubectl create namespace argocd`

`kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml`

### Modify the svc to loadbalancer 
<img width="829" height="71" alt="image" src="https://github.com/user-attachments/assets/da334437-640a-4139-8c1e-003c22b3b363" />


### Get the initial admin password for Argo CD:

`kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo`


### Create a Helm chart for the whoami application and package it and push it to GitHub Container Registry:
`helm registry login ghcr.io -u mohanramc634@gmail.com`

`helm push myapp-0.2.0.tgz oci://ghcr.io/mohanramc634/charts`

`helm pull oci://ghcr.io/mohanramc634/charts/whoami --version 0.1.0`



### Login to Argo CD and add the repo and cluster:
`argocd login 172.26.191.177 --username admin --password <password> --insecure`

`argocd --name myapprepo repo add ghcr.io/mohanramc634/charts/myapp --type helm --enable-oci --username mohanramc634@gmail.com  --password <passwd>`


`argocd cluster add akscluster-admin --name aks`



### Application

```yaml

apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
spec:
  destination:
    namespace: default
    server: https://kubernetes.default.svc
  source:
    path: .
    repoURL: oci://ghcr.io/mohanramc634/charts/myapp
    targetRevision: 0.1.0
    helm:
      valueFiles:
        - values.yaml
      parameters:
        - name: replicaCount
          value: '2'
  sources: []
  project: default
  syncPolicy:
    automated:
      prune: false
      selfHeal: false
      enabled: true
```

### Application set

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: whoami-appset
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - cluster: default
            url: https://kubernetes.default.svc
            env: default
            namespace: whoami-default
            imageTag: "v1.9.0"
            replicaCount: "1"
            serviceType: ClusterIP
            servicePort: "80"
          - cluster: akscluster-admin
            url: https://akscluster-dns-4hexfcnv.hcp.centralus.azmk8s.io:443  # replace with actual URL
            env: aks
            namespace: whoami-aks
            imageTag: "v1.9.0"
            replicaCount: "2"
            serviceType: LoadBalancer
            servicePort: "80"
  template:
    metadata:
      name: "whoami-{{cluster}}"
    spec:
      project: default
      source:
        repoURL: oci://ghcr.io/mohanramc634/charts/myapp
        chart: myapp
        targetRevision: 0.1.0
        helm:
          values: |
            image:
              repository: traefik/whoami
              tag: "{{imageTag}}"
            replicaCount: {{replicaCount}}
            service:
              type: {{serviceType}}
              port: {{servicePort}}
      destination:
        server: "{{url}}"
        namespace: "{{namespace}}"
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
```
