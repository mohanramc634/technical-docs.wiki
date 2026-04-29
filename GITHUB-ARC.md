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

# Custom runner installation steps

```
FROM ghcr.io/actions/actions-runner:latest
USER root

# Install JDK 17, Maven, and Buildah
RUN apt-get update && apt-get install -y --no-install-recommends \
    openjdk-17-jdk \
    maven \
    buildah \
    fuse-overlayfs \
    uidmap \
    curl \
    git \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Set JAVA_HOME
ENV JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
ENV PATH="${JAVA_HOME}/bin:${PATH}"

# Ensure uidmap tools are setuid root (critical for rootless namespace mapping)
RUN chmod u+s /usr/bin/newuidmap /usr/bin/newgidmap

# Configure subuid/subgid — wipe and rewrite to avoid duplicates
RUN echo "root:0:1" > /etc/subuid && \
    echo "root:1:65536" >> /etc/subuid && \
    echo "runner:100000:65536" >> /etc/subuid && \
    echo "root:0:1" > /etc/subgid && \
    echo "root:1:65536" >> /etc/subgid && \
    echo "runner:100000:65536" >> /etc/subgid

# Configure Buildah to use vfs instead of overlay — works without kernel user namespace support
RUN mkdir -p /etc/containers && \
    printf '[storage]\ndriver = "vfs"\n' > /etc/containers/storage.conf

# Configure registries
RUN printf '[registries.search]\nregistries = ["docker.io", "ghcr.io"]\n' \
    > /etc/containers/registries.conf

# Buildah policy — allow all image sources
RUN mkdir -p /etc/containers && \
    printf '{"default":[{"type":"insecureAcceptAnything"}]}\n' \
    > /etc/containers/policy.json

USER runner

ENV BUILDAH_ISOLATION=chroot
ENV STORAGE_DRIVER=vfs
```
```
githubConfigUrl: "https://github.com/mohanramc634/petclinic"
githubConfigSecret: gh-app-secret

minRunners: 0
maxRunners: 5
runnerScaleSetName: "petclinic-runner"
template:
  spec:
    imagePullSecrets:
      - name: ghcr-pull-secret
    containers:
      - name: runner                          # must match exactly
        image: "ghcr.io/mohanramc634/arc-runner-buildah:latest"
        command: ["/home/runner/run.sh"]
        imagePullPolicy: Always
        securityContext:
          privileged: true
          allowPrivilegeEscalation: true      # add this
          capabilities:
            add:
              - SYS_ADMIN                     # add this
              - SETUID
              - SETGID
              - FOWNER
              - CHOWN
        env:
          - name: BUILDAH_ISOLATION
            value: chroot
          - name: STORAGE_DRIVER
            value: vfs
        volumeMounts:
          - name: dev-fuse
            mountPath: /dev/fuse
    volumes:
      - name: dev-fuse
        hostPath:
          path: /dev/fuse
```


```
kubectl create secret docker-registry ghcr-pull-secret   --namespace arc-runners   --docker-server=ghcr.io   --docker-username=mohanramc634   --docker-password=xyz
```