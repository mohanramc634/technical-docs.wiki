Welcome to the technical-docs wiki!

# Install K3s cluster
curl -sfL https://get.k3s.io | sh -s - --disable traefik

# Install Argo CD in the cluster:
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml



# Create a Helm chart for the whoami application and package it and push it to GitHub Container Registry:
helm registry login ghcr.io -u mohanramc634@gmail.com
helm push myapp-0.2.0.tgz oci://ghcr.io/mohanramc634/charts
helm pull oci://ghcr.io/mohanramc634/charts/whoami --version 0.1.0
