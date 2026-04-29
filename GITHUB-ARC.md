# Install ARC controller (uses GitHub's OCI Helm registry)
NAMESPACE="arc-system"
```
helm install arc --namespace "${NAMESPACE}" --create-namespace oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller
```

# Verify ARC controller pod
kubectl get pods -n arc-system
# Create ns
 kubectl create ns arc-runners

# Step 3 — Create the Kubernetes Secret
kubectl create secret generic gh-app-secret   --namespace arc-runners   --from-literal=github_app_id="3497022"   --from-literal=github_app_installation_id="126924665"   --from-literal=github_app_private_key="$(cat key.pem)"


# runner-scale-set-values.yaml
```
githubConfigUrl: "https://github.com/mohanramc634/petclinic" # org-level runners
githubConfigSecret: gh-app-secret               # swap from gh-pat-secret

minRunners: 0
maxRunners: 5
runnerScaleSetName: "petclinic-runner"
```
# step 5 - install runner
helm upgrade --install petclinic-runner   --namespace arc-runners   oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set   -f values.yml

```
kubectl create secret docker-registry ghcr-pull-secret   --namespace arc-runners   --docker-server=ghcr.io   --docker-username=mohanramc634   --docker-password=xyz
```