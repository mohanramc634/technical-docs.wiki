# Step 1 — Add the KEDA Helm chart repo
helm repo add kedacore https://kedacore.github.io/charts
helm repo update

# Step 2 — Install KEDA into its own namespace
helm install keda kedacore/keda \
  --namespace keda \
  --create-namespace

# Step 3 — Verify it's running (you should see 2 pods)
kubectl get pods -n keda

# Rabbitmq deployment


```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rabbitmq
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: rabbitmq
  template:
    metadata:
      labels:
        app: rabbitmq
    spec:
      containers:
        - name: rabbitmq
          image: rabbitmq:3-management
          ports:
            - containerPort: 5672
              name: amqp
            - containerPort: 15672
              name: management
          env:
            - name: RABBITMQ_DEFAULT_USER
              value: "admin"
            - name: RABBITMQ_DEFAULT_PASS
              value: "admin123"
          resources:
            requests:
              cpu: "200m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
```
# Service
```
apiVersion: v1
kind: Service
metadata:
  name: rabbitmq
  namespace: default
spec:
  selector:
    app: rabbitmq
  ports:
    - name: amqp
      port: 5672
      targetPort: 5672
    - name: management
      port: 15672
      targetPort: 15672
```
# ScaledObject
```
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: rabbitmq-scaledobject
  namespace: default
spec:
  scaleTargetRef:
    name: queue-worker            # must match your Deployment name

  pollingInterval: 10             # check queue every 10 seconds
  cooldownPeriod:  30             # wait 30s before scaling back down
  minReplicaCount: 0              # scale to zero when queue is empty
  maxReplicaCount: 10             # never go above 10 pods

  triggers:
    - type: rabbitmq
      metadata:
        queueName: my-task-queue
        queueLength: "5"          # 1 pod per 5 messages in queue
      authenticationRef:
        name: rabbitmq-trigger-auth   # references the TriggerAuthentication below
```
# TriggerAuthentication
```
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: rabbitmq-trigger-auth
  namespace: default
spec:
  secretTargetRef:
    - parameter: host
      name: rabbitmq-secret
      key: host
```
# rabbitmq-secret.yaml

```
apiVersion: v1
kind: Secret
metadata:
  name: rabbitmq-secret
  namespace: default
type: Opaque
stringData:
  host: "amqp://admin:admin123@rabbitmq.default.svc.cluster.local:5672/"
```
# queue-worker-deployment

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: queue-worker
  namespace: default
spec:
  replicas: 0
  selector:
    matchLabels:
      app: queue-worker
  template:
    metadata:
      labels:
        app: queue-worker
    spec:
      containers:
        - name: worker
          image: busybox
          command:
            - sh
            - -c
            - |
              echo "Worker started"
              while true; do
                echo "Processing..."
                sleep 5
              done
```