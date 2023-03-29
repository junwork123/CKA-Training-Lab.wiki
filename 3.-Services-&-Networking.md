## Understand host networking configuration on the cluster nodes.

### Host Networking Configuration

`kube-proxy` manages Networking of Pods. it has 2 proxy modes

- `Iptables Mode` is standard mode. `kube-proxy` watches the Kubernetes control plane for the addition and removal of Service and Endpoint objects. For each Service, it installs iptables rules, which capture traffic to the Service's clusterIP and port, and redirect that traffic to one of the Service's backend sets.
- `IPVS Mode` The IPVS mode is an improved method by borrowing some methods of IPtable Mode. it is faster than `Iptables Mode` and provides convenient L4 features. but, as the number of nodes increase, bottlenecks occur.
- if you want to check `kube-proxy` mode, try this out

```bash
kubectl logs -f ${kube-proxy pod name} -n kube-system
```

---

## Understand connectivity between Pods.

### [Connectivity between pods](https://www.ibm.com/docs/en/cloud-private/3.1.2?topic=networking-kubernetes-network-model)

Kubernetes is all about sharing machines between applications

- All containers that are associated with the pods are assigned a network address
- The container network interface (`CNI`) is responsible for providing IP addresses to the pods that are running in Kubernetes and programming the worker nodes to route the packets
- The pod IPs are drawn from an IP pool that was created at installation time and usually must be selected from within the RFC1918 private network range. These IPs, also called the pod network CIDR

---

## Understand ClusterIP, NodePort, LoadBalancer service types and endpoints.

### [Service](https://kubernetes.io/docs/concepts/services-networking/service/)

Service is a method for exposing a network application that is running as one or more [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) in Kubernetes cluster.

- Each Service object defines a logical set of endpoints (usually these endpoints are Pods) along with a policy about how to make those pods accessible.
- `EndpointSlice` is a Kubernetes resource that provides a scalable and efficient way to represent a set of network endpoints, such as IP addresses and ports, for a specific Service. it matchs Kubernetes updates the `EndpointSlice` for a Service whenever the set of Pods in a Service changes.
- Here is an simple example of inline command creation.

```bash
kubectl create service clusterip svc-internal --tcp=${INSIDE PORT}:${TARGETPORT}
# or connect to specific deployment
kubectl create deployment my-deployment --image=k8s.gcr.io/echoserver:1.4
kubectl expose deployment my-deployment --name=svc-clusterip --port=80 --target-port=80 --type=ClusterIP
---
# The result are as follows
apiVersion: v1            
  kind: Service
  metadata:
    name: svc-clusterip
  spec:
    type: ClusterIP       
    selector:
      app: svc-example      
    ports:                  
      - protocol: TCP
        port: 80            
        targetPort: 80      
```

- And Here is another example of Service Definition with Label Selector. we can bind the `targetPort` of the Service to the Pod port in the following way

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    app.kubernetes.io/name: proxy
spec:
  containers:
  - name: nginx
    image: nginx:stable
    ports:
      - containerPort: 80
        name: http
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app.kubernetes.io/name: proxy
  ports:
  - name: http
    protocol: TCP
    port: 80
    targetPort: 9376
  - name: https
    protocol: TCP
    port: 443
    targetPort: 9377
```

- From there, you can see `EndpointSlice`  created to match any pod discovered using the `app: proxy` label.

```bash
kubectl get endpoints -A

NAMESPACE     NAME                   ADDRESSTYPE   PORTS        ENDPOINTS   
default       nginx-service-4qlck    IPv4          9376         172.30.1.2
...
```

```bash
# The result are as follows
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: nginx-service # by convention, use the name of the Service
                     # as a prefix for the name of the EndpointSlice
  labels:
    # You should set the "kubernetes.io/service-name" label.
    # Set its value to match the name of the Service
    kubernetes.io/service-name: nginx-service
addressType: IPv4
ports:
  - name: '' # empty because port 9376 is not assigned as a well-known
             # port (by IANA)
    appProtocol: http
    protocol: TCP
    port: 9376
endpoints:
  - addresses:
      - "172.30.1.2"
```

### [Service Type](https://www.ibm.com/docs/en/cloud-private/3.1.2?topic=networking-kubernetes-service-types)

Service has 3 types for exposing Pod

- `ClusterIP` (default)
    - `ClusterIP` is expose applications inside the cluster network. The ClusterIP provides a load-balanced IP address. One or more pods that match a label selector can forward traffic to the IP address.
        
        ![Untitled](Untitled.png)
        
- `NodePort`
    - `NodePort` builds on top of `ClusterIP` type services by exposing the ClusterIP service outside of the cluster on high ports. Applications or users are accessing application from outside the cluster.(Port Range is between 30000-32767)
        
        ![Untitled](Untitled%201.png)
        
    
    - NodePort can be useful when manually configuring external load balancers to forward layer 4 traffic from clients outside of the cluster to a particular set of pods that are running in the Kubernetes cluster.
        
        ![Untitled](Untitled%202.png)
        
- `LoadBalancer`
    - The `LoadBalancer` service type is built on top of `NodePort`
     service types by provisioning and configuring external load balancers.
        
        ![Untitled](Untitled%203.png)
        
    

---

## Know how to use Ingress controllers and Ingress resources.

### [Ingress](https://www.ibm.com/docs/en/cloud-private/3.1.2?topic=networking-ingress-resources)

`Ingress Resources` are used to proxy L7 traffic to containers in the cluster.

- `Ingress resources` require an `ingress controller` component to run.  *ex) Nginx, Kong, GKE ingress etc*
- `Ingress Controller` can manage following features.
    - SSL termination
    - Advanced load balancing(like Weight-based LB)
    - Name-based virtual hosting.
- `Ingress Controller` can be deployed if isolation between namespaces is required.
- Here is an example of ingress creation with some rules.
    - Host DNS is `api.example.com`
    - LoadBalance request to service with following rules.
    - `/api/customer/*` → `customer-api`  Service with Port `4191`
    - `/api/orders/*` → `orders-api`  Service with Port `9090`
    - secure by using `TLS` private key and certificate.

```bash
# create tls secret
kubectl create secret tls default-tls-cert --key=/path/to/tls.key --cert=/path/to/tls.crt

kubectl create ingress api-ingress \
--rule='api.example.com/api/customer/*=customer-api:4191' \
--rule='api.example.com/api/orders/*=orders-api:9090' \
--annotation ingress.kubernetes.io/rewrite-target=/ \
--default-ssl-certificate=api-tls-secret \
---
# The result are as follows
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  annotations:
    ingress.kubernetes.io/rewrite-target: /
  name: api-ingress
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - backend:
          serviceName: customer-api
          servicePort: 4191
        path: /api/customer/*
      - backend:
          serviceName: orders-api
          servicePort: 9090
        path: /api/orders/*
  tls:
  - hosts:
    - api.example.com
    secretName: api-tls-secret
```

### [NetworkPolicies](https://www.ibm.com/docs/en/cloud-private/3.1.2?topic=guide-network-policy)

Network policy resource is a set of network traffic rules that are applied to a group of pods in a Kubernetes cluster.

- The network policy specifies how a pod is allowed to communicate with others.
- Here are some examples of Network Policy
    - To deny all ingress :
    
    ```yaml
    kind: NetworkPolicy
    apiVersion: networking.k8s.io/v1
    metadata:
      name: default-deny-all-ingress
      namespace: prod
    spec:
      podSelector: {}
      ingress: []
    ```
    
    - To deny all external egress :
    
    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
      name: deny-external-egress
      namespace: prod
    spec:
      podSelector: {}
      policyTypes:
      - Egress
      egress:
      - to:
        - namespaceSelector: {}
    ```
    
    - Whitelist pod ingress traffic :
    
    ```yaml
    kind: NetworkPolicy
    apiVersion: networking.k8s.io/v1
    metadata:
      name: customer-api-allow-web
      namespace: prod
    spec:
      podSelector:
        matchLabels:
          app: customer
      ingress:
        - ports:
          - port: 80
          from:
          - podSelector:
              matchLabels:
                app: web
    ```
    
    - Allow all external ingress traffic :
    
    ```yaml
    kind: NetworkPolicy
    apiVersion: networking.k8s.io/v1
    metadata:
      name: web-allow-external
      namespace: prod
    spec:
      podSelector:
        matchLabels:
          app: web
      ingress:
      - ports:
        - port: 80
        from: []
    ```
    
    - Whitelist pod egress to external subnets
    
    ```yaml
    kind: NetworkPolicy
    apiVersion: networking.k8s.io/v1
    metadata:
      name: customer-api-allow-web
      namespace: prod
    spec:
      podSelector:
        matchLabels:
          app: orders
      policyTypes:
      - Egress
      egress:
      - ports:
        - port: 3306
        to:
        - ipBlock:
            cidr: 172.16.32.0/27
    ```
    

---

## Know how to configure and use CoreDNS.

### **[Service discovery](https://www.ibm.com/docs/en/cloud-private/3.1.2?topic=networking-service-discovery-kube-dns)**

`CoreDNS` resolves DNS for all services that are running in Kubernetes and forwarding name lookups against upstream name servers on behalf of containers.

- `CoreDNS` is installed with the following default [Corefile](https://coredns.io/2017/07/23/corefile-explained/) :

```yaml
kubectl get cm coredns -n kube-system -o yaml

---
# The result are as follows
# you can change some option values
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        errors
        health {
            lameduck 5s
        }
        ready
        kubernetes cluster.local in-addr.arpa ip6.arpa {
            pods insecure
            fallthrough in-addr.arpa ip6.arpa
            ttl 30
        }
        prometheus :9153
        forward . /etc/resolv.conf
        cache 30
        loop
        reload
        loadbalance
    }
```

- DNS query in different namespaces may return different results
- Service Fully Qualified Domain Name (`FQDN`) can be reached form any Namespace in the entire cluster.
- `FQDN` has the following format:
    - `<SERVICE NAME>.<NAMESPACE NAME>.svc.<CLUSTER DOMAIN>`
    - Default `<CLUSTER DOMAIN>` is `cluster.local`
    - Examples:
        - `my_service.default.svc.cluster.local`
        - `my_service.testing.svc.my_company.com`
    - Check FQDN like this
    
    ```bash
    host web-service.default.svc.cluster.local
    web-service.default.svc.cluster.local has address 10.106.112.101
    ```
    

---

## Choose an appropriate container network interface plugin.

### [CNI Add-ons](https://kubernetes.io/docs/concepts/cluster-administration/addons/#networking-and-network-policy)

The Container Network Interface (`CNI`) plug-in is responsible for providing a network fabric for the containers to communicate with each Pods across the cluster.

- By default kubelet looks into `/etc/cni/net.d` to discover the CNI plugin.
- • To check the cni plugins which kubelet needs to be used.

```bash
ls /etc/cni/net.d
10-canal.conflist  calico-kubeconfig

cat calico-kubeconfig
---
# Kubeconfig file for Calico CNI plugin. Installed by calico/node.
apiVersion: v1
kind: Config
clusters:
- name: local
  cluster:
    server: https://10.96.0.1:443
    certificate-authority-data: "..."
users:
- name: calico
  user:
    token: ...
contexts:
- name: calico-context
  context:
    cluster: local
    user: calico
```

- Example network plugin installation (Calico)

```bash
kubectl apply -https://docs.projectcalico.org/manifests/calico-typha.yaml
```