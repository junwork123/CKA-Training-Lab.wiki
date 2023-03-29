# Workloads & Scheduling

## Understand deployments and how to perform rolling update and rollbacks.

### [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

A Deployment provides declarative updates for [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) and [ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/).

```yaml
# Create Deployment
kubectl create -f dep-nginx.yaml

# Get Deployments
kubectl get deployments

# Update Deployment
kubectl edit deployment.v1.apps/nginx-deployment

# See rollout status
kubectl rollout status deployment.v1.apps/nginx-deployment

# Describe Deployment
kubectl describe deployment

# Rolling back to a previous revision
kubectl rollout undo deployment.v1.apps/nginx-deployment

# Increase replicas number for nginx-deployment
kubectl scale deployment/nginx-deployment --replicas=5

# Using autoscaling
kubectl autoscale deployment/nginx-deployment --min=2 --max=5
```

- You describe a desired state in a Deployment, and the Deployment [Controller](https://kubernetes.io/docs/concepts/architecture/controller/) changes the actual state to the desired state at a controlled rate.

```bash
# For example of Nginx deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```

- Here are 3 fields in deployment definitions
    - `replicas` is the desired number of replicas.
    - `selector` is used to select which Pods the Deployment should manage.
    - `template` specifies the Pod template that should be used to create new Pods when scaling up or replacing existing ones.
- When a Deployment is updated like version up, the Controller will create a new ReplicaSet with the updated Pod template, and gradually replace the old ReplicaSet's Pods with new ones until the desired state is achieved. This process is known as a `rolling update`
- The `kubectl rollout` command can be used to perform rolling updates and rollbacks of Deployments.
    
    ```bash
    # For example, to rollout a new version of a deployment, 
    # you can use the following command
    kubectl rollout deployment/my-deployment
    
    kubectl rollout status deployment/my-deployment
    
    kubectl rollout history deployment/my-deployment
    
    kubectl rollout undo deployment/my-deployment
    ```
    

---

## Use ConfigMaps and Secrets to configure applications.

### [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/)

A ConfigMap is an API object used to store non-confidential data in key-value pairs. 

- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) can consume ConfigMaps as environment variables, command-line arguments, or as configuration files in a [volume](https://kubernetes.io/docs/concepts/storage/volumes/).
- A ConfigMap allows you to decouple environment-specific configuration from your [container images](https://kubernetes.io/docs/reference/glossary/?all=true#term-image), so that your applications are easily portable.
- ConfigMap does not provide secrecy or encryption. If the data you want to store are confidential, use a [Secret](https://kubernetes.io/docs/concepts/configuration/secret/) rather than a ConfigMap, or use additional (third party) tools to keep your data private.
- To create a ConfigMap, you can use the following command:

```bash
# This will create a ConfigMap with two key-value pairs. 
kubectl create configmap my-config \
--from-literal=key1=value1 \
--from-literal=key2=value2
```

- Here is an example of ConfigMap definition and apply to Pod.

```yaml
# For example of ConfigMap definition 
# has some keys with single values, 
# and other keys where the value 
# looks like a fragment of a configuration format
apiVersion: v1
kind: ConfigMap
metadata:
  name: game-demo
data:
  # property-like keys
  # each key maps to a simple value
  player_initial_lives: "3"
  ui_properties_file_name: "user-interface.properties"

  # file-like keys
  # it is hard to create with inline command :(
  game.properties: |
    enemy.types=aliens,monsters
    player.maximum-lives=5    
  user-interface.properties: |
    color.good=purple
    color.bad=yellow
    allow.textmode=true
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-demo-pod
spec:
  containers:
    - name: demo
      image: alpine
      command: ["sleep", "3600"]
      env:
        # Define the environment variable
        - name: PLAYER_INITIAL_LIVES # Notice that the case is different here
                                     # from the key name in the ConfigMap.
          valueFrom:
            configMapKeyRef:
              name: game-demo           # The ConfigMap this value comes from.
              key: player_initial_lives # The key to fetch.
        - name: UI_PROPERTIES_FILE_NAME
          valueFrom:
            configMapKeyRef:
              name: game-demo
              key: ui_properties_file_name
      volumeMounts:
      - name: config
        mountPath: "/config"
        readOnly: true
  volumes:
  # You set volumes at the Pod level, then mount them into containers inside that Pod
  - name: config
    configMap:
      # Provide the name of the ConfigMap you want to mount.
      name: game-demo
      # An array of keys from the ConfigMap to create as files
      items:
      - key: "game.properties"
        path: "game.properties"
      - key: "user-interface.properties"
        path: "user-interface.properties"
```

### [Secret](https://kubernetes.io/docs/concepts/configuration/secret/)

Secrets are similar to [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/), but are specifically intended to hold confidential data.

- A Secret is an object that contains a small amount of sensitive data such as a password, a token, or a key. Such information might otherwise be put in a [Pod](https://kubernetes.io/docs/concepts/workloads/pods/) specification or in a [container image](https://kubernetes.io/docs/reference/glossary/?all=true#term-image). Using a Secret means that you don't need to include confidential data in your application code.
- (Optional) In order to safely use Secrets, take the following steps:
    - **[Enable Encryption at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) for Secrets.**
    - **[Enable or configure RBAC rules](https://kubernetes.io/docs/reference/access-authn-authz/authorization/) with least-privilege access to Secrets.**
    - **Restrict Secret access to specific containers.**
    - **[Consider using external Secret store providers](https://secrets-store-csi-driver.sigs.k8s.io/concepts.html#provider-for-the-secrets-store-csi-driver).**
- To create a Secret, you can use a similar command:

```bash
# Create a Secret with two key-value pairs from literal
kubectl create secret generic my-secret \
--from-literal=username=myuser \
--from-literal=password=mypassword

# Create a Secret from files
kubectl create secret generic ssh-key-secret \
--from-file=ssh-privatekey=/path/to/.ssh/id_rsa \
--from-file=ssh-publickey=/path/to/.ssh/id_rsa.pub
```

- Here is an example of Secret definition and apply to Pod.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: ssh-key-secret
type: Opaque
data:
  ssh-privatekey: <base64-encoded contents of /path/to/.ssh/id_rsa>
  ssh-publickey: <base64-encoded contents of /path/to/.ssh/id_rsa.pub>
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-test-pod
  labels:
    name: secret-test
spec:
  volumes:
  - name: secret-volume
    secret:
      secretName: ssh-key-secret
  containers:
  - name: ssh-test-container
    image: mySshImage
    volumeMounts:
    - name: secret-volume
      readOnly: true
      mountPath: "/etc/secret-volume"
```

---

## Know how to scale applications.

### [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

ReplicaSet is purpose is to maintain a stable set of replica Pods running.

- there are 3 fields in deployment definitions
    - `replicas` is the desired number of replicas.
    - `selector` is used to select which Pods the Deployment should manage.
    - `template` specifies the Pod template that should be used to create new Pods when scaling up or replacing existing ones.
- Here are differences between `Deployment`  and `replicaSet`
    - `Deployment` : A `Deployment` is a higher-level concept that manages ReplicaSets and provides declarative updates to Pods, while a `ReplicaSet` is responsible for maintaining a stable set of replica Pods running at any given time.
        
        `Deployments` are more commonly used because they provide additional features such as rolling updates and rollbacks
        
- To create a ReplicaSet, you can use the following command:

```bash
kubectl create replicaset my-replicaset \
--replicas=3 \
--selector=app=myapp \
--template=my-pod-template.yaml
```

- Here is an example of ReplicaSet definition

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend
  labels:
    app: guestbook
    tier: frontend
spec:
  # modify replicas according to your case
  replicas: 3
  selector:
    matchLabels:
      tier: frontend
  template:
    metadata:
      labels:
        tier: frontend
    spec:
      containers:
      - name: php-redis
        image: gcr.io/google_samples/gb-frontend:v3
```

- (Optional) HorizontalPodAutoscaler
    
    `HorizontalPodAutoscaler` is a Kubernetes resource that scales the number of replicas in a `ReplicaSet` or `Deployment` based on the observed CPU utilization or other custom metrics.
    
    So, `HorizontalPodAutoscaler` can be used with `ReplicaSet` or `Deployment` to automatically scale the number of replicas based on observed CPU utilization or custom metrics.
    

```yaml
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: frontend-scaler
spec:
  scaleTargetRef:
    kind: ReplicaSet
    name: frontend
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 50
```

---

## Understand the primitives used to create robust, self-healing, application deployments.

### [Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) and [Restart Policies](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#restart-policy)

To create robust, self-healing application deployments, Kubernetes provides various primitives such as liveness probes, readiness probes, and Pod restart policies. 

- `Liveness probes` are used to check if an application is running correctly, and if it's not, Kubernetes will restart the container.
- `Readiness probes` are used to check if an application is ready to receive traffic, and if it's not, Kubernetes will remove the Pod from the service endpoint.
- `Pod restart policies` define how Kubernetes should handle container failures and restarts. this field has possible values `Always`, `OnFailure`, and `Never`. The default value is Always.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
  - name: my-container
    image: my-image
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
        httpHeaders:
        - name: Custom-Header
          value: Awesome
      initialDelaySeconds: 10
      periodSeconds: 5
    readinessProbe:
      httpGet:
        path: /readiness
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 3
    restartPolicy: Always
```

---

## Understand how resource limits can affect Pod scheduling.

### [Resource limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

Resource limits can affect Pod scheduling, as Kubernetes needs to ensure that there are enough resources available on a node to schedule a Pod. 

- If a Pod requires more resources than are available on a node, it will not be scheduled.
- To set resource limits on a Pod, you can use the following YAML configuration:

```yaml
# This will set the CPU and memory limits and requests for the container.
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
  - name: my-container
    image: my-image
    resources:
      limits:
        cpu: 500m
        memory: 512Mi
      requests:
        cpu: 200m
        memory: 256Mi
```

- (Optional) A resource quota provides constraints that limit aggregate resource consumption per namespace.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: quota-example
  namespace: my-namespace
spec:
  hard:
    pods: "10"
    requests.cpu: "2"
    requests.memory: 2Gi
    limits.cpu: "4"
    limits.memory: 4Gi
```

---

## Awareness of manifest management and common templating tools.

### [Helm](https://kubernetes.io/blog/2016/10/helm-charts-making-it-simple-to-package-and-deploy-apps-on-kubernetes/)

<aside>
💡 Associated links were created at 2016, but it is enough to understand concept of helm.

</aside>

`Helm` is the `package manager` and allows users to easily templatize their Kubernetes manifests and provide a set of configuration parameters that allows users to customize their deployment.

- helm works with Charts are kind of packages which provides continuous integration for pull requests, as well as automated releases of Charts in the master branch.
    
    (The home for these Charts is the [Kubernetes Charts repository](https://github.com/kubernetes/charts))
    
- Here are some key features and benefits of using Helm:
    - **Simplified application deployment**
    - **Easy Chart creation and sharing**
    - **Versioning and rollbacks**
    - **Customization**
- Here's an overview of the basic usage of Helm:
1. **Install Helm**
2. **Create a Chart**
3. **Customize the Chart**
4. **Package the Chart**
5. **Install the Chart**
6. **Upgrade or rollback the Chart**

```bash
# general usage of helm command
helm init

helm package ${path-to-chart-directory}

helm repo add ${repository-name} ${repository-url}

helm install ${chart-name}

helm list

helm upgrade ${release-name} ${chart-name}

helm rollback ${release-name} ${revision-number}

helm delete ${release-name}
```