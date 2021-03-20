# **Kubernetes Commands:**
***

## **Node**

> ### **Schedule**
> * _kubectl drain \<Node Name\>_ - New pods are moved to other nodes_

> * _kubectl cordon \<Node Name\>_ - will make the node as un-schedulable_

> * _kubectl uncordon \<Node Name\>_ - will make the ndoe schedulable_


> ### **Taint a Node**
> * _kubectl taint node node01 key=value:effect [NoSchedule | NoExecute | PreferNoSchedule]_
> * _kubectl taint node node01 spray=mortein:NoSchedule_

> ### **Untaint a Node** ( '-' char at the end)
> * _kubectl taint node node01 key=value:effect-_
> * _kubectl taint node node01 spray=mortein:NoSchedule-_

> ### Labels

> * _kubectl get nodes node01 --show-labels_
> * _kubectl label nodes node01 color=blue_
> * _kubectl get pods -l 'env in (dev,prod)' --show-labels_

 
## **Namespace**
> * _kubectl create namespace web_
> * _kubectl label namespace/web app=web_



## **Metrics**

> * _kubectl top po_



##  **POD**


> ### **Create**
> * _kubectl run nginx --image=nginx -l key=value --restart=Never --dry-run -o yaml > nginx.yml_

> ### **Create Temporary pod**
> * _kubectl run busybox --image=busybox -it --rm --restart=Never -- /bin/sh -c 'echo hello world'_

> ### **set resources**
> * _kubectl set resources po nginx-prod -- limits=cpu=200m,memory=512Mi --requests=cpu=100m,memory=256Mi_


> ### **show labels for pod**
> * _kubectl get pods --show-labels_

> ### **Annotations**
> * _kubectl annotate pod nginx-dev-pod name=webapp_
> * _kubectl annotate pod nginx-prod-pod name=webapp_

> ### **Verify**
> * _kubectl describe po nginx-dev-pod | grep -i annotations_
> * _kubectl describe po nginx-prod-pod | grep -i annotations_



##  **Deployment**


> ###  **Create:**
> * _kubectl create deployment my-dep --image=nginx --replicas=3_
-or-
> * _kubectl create -f deployment-defn.yaml_
-or- 
> * _kubectl apply -f deployment-defn.yaml_ 
	

> ###  **rollout upgrade and rollout undo:**

> * _kubectl get deployments_
> * _kubectl apply -f deployment-defn.yaml_ 
-or-
> * _kubectl set image deployment/myapp-deployment nginx=nginx:1.9.1_
-or-
> * _kubectl --record deployment.apps/nginx-deployment set image deployment.v1.apps/nginx-deployment nginx=nginx:1.16.1_
-or-
> * _kubectl set image deployment/nginx-deployment nginx=nginx:1.16.1 --record_

> * _kubectl rollout status deployment/myapp-deployment_
> * _kubectl rollout history deployment/myapp-deployment_
> * _kubectl rollout undo deployment/myapp-deployment_


##  **Sidecar**


##  **Daemonset**


##  **statefulset**


## **Service**


##  **PV and PVC**


## **Taint and Tolerance**


> ### **Taint a Node**

> * _kubectl taint node node01 key=value:effect [NoSchedule | NoExecute | PreferNoSchedule]_
> * _kubectl taint node node01 spray=mortein:NoSchedule_

> ###  **Untaint a Node ( '-' char at the end)

> * _kubectl taint node node01 key=value:effect-_
> * _kubectl taint node node01 spray=mortein:NoSchedule-_

>POD spec:

>tolerations:
> - key: "key"
>   operator: "Equal"
>   value: "value"
>   effect: "NoSchedule"
 
>To see taints on node
> * _kubectl describe node node01 | grep -i taints_
 


##  **Labels and affinity**


> ### **Labels**
> * _kubectl get nodes node01 --show-labels_
> * _kubectl label nodes node01 color=blue_

> ### **Affinity set on pod spec**
> spec:
>   affinity:
>     nodeAffinity:
>       requiredDuringSchedulingIgnoredDuringExecution:
>         nodeSelectorTerms:
>         - matchExpressions:
>           - key: kubernetes.io/e2e-az-name
>             operator: In
>             values:
>             - e2e-az1
>             - e2e-az2
>       preferredDuringSchedulingIgnoredDuringExecution:
>       - weight: 1
>         preference:
>           matchExpressions:
>           - key: another-node-label-key
>             operator: In
>             values:
>             - another-node-label-value

##  **Ingress


##  **configmap


##  **Utilities

> ### **Jsonpath
> * _kubectl get pods --all-namespaces -o jsonpath='{range.items[*].status.initContainerStatuses[*]}{.containerID}{"\n"}{end}' | cut -d/ -f3_
> * _kubectl -n management get pod,svc -o=jsonpath="{range .items[*]}{.metadata.name}{'\n'}"_
> * _kubectl get pod,svc -o jsonpath="{range .items[*]}{.metadata.name}{'\t'}{.metadata.namespace}{'\n'}"
JSONPATH='{range .items[*]}{@.metadata.name}:{range@.status.conditions[*]}{@.type}={@.status};{end}{end}' && kubectl get nodes -o jsonpath="$JSONPATH" | grep "Ready=True" > /opt/node-status_
> * _kubectl get pods -o=jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.podIP}{"\n"}{end}'_

> ### **using jquery
> * _kubectl get nodes -o json | jq -r '.items[] | select(.spec.taints|not) | select(.status.conditions[].reason=="KubeletReady" and .status.conditions[].status=="True") | .metadata.name' | wc -l _

> ### **custom columns
> * _kubectl get pods -o=custom-columns=image:.spec.containers[].image_
> * _kubectl get nodes -o customcolumns=NAME:.metadata.name,TAINTS:.spec.taints --no-headers_

> ### **Sort
> * _kubectl get pods --sort-by=.metadata.creationTimestamp_
> * _kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'_
> * _kubectl get pv --sort-by=.spec.capacity.storage_
> * _kubectl get events --sort-by=.metadata.creationTimestamp >test-file.log_


> ### **Certificates
> // Verify Public Key / Certificate 
> _fileOpenssl x509 -in certificate.crt -noout -text_

>// Verify Private Key
> _Openssl rsa -in “private-key” -check_

>// Verify CSR
> _Openssl req -text -noout -verify_



##  **role and rolebinding**


> ### **role**
> apiVersion: rbac.authorization.k8s.io/v1
> kind: Role
> metadata:
>  namespace: default
>  name: pod-reader
> rules:
> - apiGroups: [""] # "" indicates the core API group
>  resources: ["pods"]
>  verbs: ["get", "watch", "list"]

> ### **rolebinding to role**
>apiVersion: rbac.authorization.k8s.io/v1
> # This role binding allows "jane" to read pods in the "default" namespace.
> # You need to already have a Role named "pod-reader" in that namespace.
> kind: RoleBinding
> metadata:
>  name: read-pods
>  namespace: default
> subjects:
> # You can specify more than one "subject"
> - kind: User
>  name: jane # "name" is case sensitive
>  apiGroup: rbac.authorization.k8s.io
> roleRef:
>  # "roleRef" specifies the binding to a Role / ClusterRole
>  kind: Role #this must be Role or ClusterRole
>  name: pod-reader # this must match the name of the Role or ClusterRole you wish to bind to
>  apiGroup: rbac.authorization.k8s.io
  
  
> ### **rolebinding to clusterrole
> apiVersion: rbac.authorization.k8s.io/v1
> # This role binding allows "dave" to read secrets in the "development" namespace.
> # You need to already have a ClusterRole named "secret-reader".
> kind: RoleBinding
> metadata:
>  name: read-secrets
>  #
>  # The namespace of the RoleBinding determines where the permissions are granted.
>  # This only grants permissions within the "development" namespace.
>  namespace: development
> subjects:
> - kind: User
>  name: dave # Name is case sensitive
>  apiGroup: rbac.authorization.k8s.io
> roleRef:
>   kind: ClusterRole
>  name: secret-reader
>  apiGroup: rbac.authorization.k8s.io

##  **clusterrole and clusterrolebinding**

> ### **clusterrole**

> * _kubectl create clusterrole demo-clusterrole --verb=create --resource=Deployment,StatefulSet,DaemonSet --dry-run=client -o yaml > clusterrole.yaml_
-or-
> apiVersion: rbac.authorization.k8s.io/v1
> kind: ClusterRole
> metadata:
>  # "namespace" omitted since ClusterRoles are not namespaced
>  name: secret-reader
> rules:
> - apiGroups: [""]
>  #
>  # at the HTTP level, the name of the resource for accessing Secret
>  # objects is "secrets"
>  resources: ["secrets"]
>  verbs: ["get", "watch", "list"]

> ### **clusterrolebinding to clusterrole
> * _kubectl create clusterrolebinding demo-role-bind --clusterrole=demo-clusterrole --serviceaccount=demo-namespace:demo-token_
-or-
> apiVersion: rbac.authorization.k8s.io/v1
> # This cluster role binding allows anyone in the "manager" group to read secrets in any namespace.
> kind: ClusterRoleBinding
> metadata:
>  name: read-secrets-global
> subjects:
> - kind: Group
>  name: manager # Name is case sensitive
>  apiGroup: rbac.authorization.k8s.io
> roleRef:
>  kind: ClusterRole
>  name: secret-reader
>  apiGroup: rbac.authorization.k8s.io

> ### **verify**
> # for users
> * _kubectl auth can-i create deployments --as=demo-namespace:demo-token_

> ### for service accounts
> * _kubectl auth can-i create deployments --as=system:serviceaccount:demo-namespace:demo-token_

##  **Cluster upgrade**

> * _systemctl deamon reload_
> * _systemctl restart kubelet_

##  **ETCD Backup and restore**

> ### **details for etcdctl params**
> * _cat /etc/kubernetes/manifests/etcd.yaml_

> ### **snapshot verify
> * _ETCDCTL_API=3 etcdctl member list --endpoints=https://192.168.56.2:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key _


> ### **snapshot save
> * _ETCDCTL_API=3 etcdctl --endpoints=https://[127.0.0.1]:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key snapshot save /opt/snapshot-pre-boot.db_


> ### **snapshot restore**

> * _ETCDCTL_API=3 etcdctl  --data-dir=/var/lib/etcd-from-backup snapshot restore /opt/snapshot-pre-boot.db_


>      --advertise-client-urls=https://172.17.0.28:2379
>      --cert-file=/etc/kubernetes/pki/etcd/server.crt
>      --client-cert-auth=true
>      --data-dir=/var/lib/etcd
>      --initial-advertise-peer-urls=https://172.17.0.28:2380
>      --initial-cluster=controlplane=https://172.17.0.28:2380
>      --key-file=/etc/kubernetes/pki/etcd/server.key
>      --listen-client-urls=https://127.0.0.1:2379,https://172.17.0.28:2379
>      --listen-metrics-urls=http://127.0.0.1:2381
>      --listen-peer-urls=https://172.17.0.28:2380
>      --name=controlplane
>      --peer-cert-file=/etc/kubernetes/pki/etcd/peer.crt
>      --peer-client-cert-auth=true
>      --peer-key-file=/etc/kubernetes/pki/etcd/peer.key
>      --peer-trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt
>      --snapshot-count=10000
>      --trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt


> ### **status

> * _ETCDCTL_API=3 	... snapshot status /backup.db -w table_

## **Troubleshooting**

> * _kubectl describe pod/node/service/pv/pvc/..._
> * _kubectl exec -it pod podname bash_
> * _kubectl get node <nodename/resourcename> -o yaml > node.yaml_
> * _kubectl get events --sort-by=.metadata.creationTimestamp_
> * _kubectl get events --field-selector involvedObject.kind=Node_
> * _kubectl get events --field-selector type=Warning_


> ### **Edit live pod/deployment, if already created. else it will create pod
> * _kubectl apply_

> ### **kill and create pod/deployment
> * _kubectl replace_

> * _kubectl apply -f_
> * _kubectl create -f_
> * _kubectl run busybox --image=busybox --restart=Never --rm -it -- env > envpod.yaml_
> * _kubectl expose (-f FILENAME | TYPE NAME) [--port=port] [--protocol=TCP|UDP|SCTP] [--target-port=number-or-name] [--name=name] [--external-ip=external-ip-of-service] [--type=type]_

The kubelet uses liveness probes to know when to restart a container. For example, liveness probes could catch a deadlock, where an application is running, but unable to make progress. Restarting a container in such a state can help to make the application more available despite bugs.
The kubelet uses readiness probes to know when a container is ready to start accepting traffic. A Pod is considered ready when all of its containers are ready. One use of this signal is to control which Pods are used as backends for Services. When a Pod is not ready, it is removed from Service load balancers.
The kubelet uses startup probes to know when a container application has started. If such a probe is configured, it disables liveness and readiness checks until it succeeds, making sure those probes don't interfere with the application startup. This can be used to adopt liveness checks on slow starting containers, avoiding them getting killed by the kubelet before they are up and running.


> * _kubectl explain pod --recursive | less_
> * _kubectl explain pod --recursive | grep -A5 tolerations_

> * _kubectl get endpoints_

 

> * _kubectl run --restart=Never --image=busybox static-busybox --dry-run -o yaml --command -- sleep 1000 > /etc/kubernetes/manifests/static-busybox.yaml_

> * _kubectl get nodes -o jsonpath='{.items[*].status.nodeInfo.osImage}' > /opt/outputs/nodes.txt_


      --advertise-client-urls=https://172.17.0.21:2379
      --cert-file=/etc/kubernetes/pki/etcd/server.crt
      --client-cert-auth=true
      --data-dir=/var/lib/etcd
      --initial-advertise-peer-urls=https://172.17.0.21:2380
      --initial-cluster=controlplane=https://172.17.0.21:2380
      --key-file=/etc/kubernetes/pki/etcd/server.key
      --listen-client-urls=https://127.0.0.1:2379,https://172.17.0.21:2379
      --listen-metrics-urls=http://127.0.0.1:2381
      --listen-peer-urls=https://172.17.0.21:2380
      --name=controlplane
      --peer-cert-file=/etc/kubernetes/pki/etcd/peer.crt
      --peer-client-cert-auth=true
      --peer-key-file=/etc/kubernetes/pki/etcd/peer.key
      --peer-trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt
      --snapshot-count=10000
      --trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt
	  
	  ETCDCTL_API=3 etcdctl member list --key=/etc/kubernetes/pki/etcd/server.key --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt



systemctl restart kubelet
journelctl -u kubelet 
enter J


[Home](https://github.com/basireddym/Kubernetes/wiki)