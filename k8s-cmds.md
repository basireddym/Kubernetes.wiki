Practice everyday:
**********************

==========
==>Node<==
==========

==> Schedule
kubectl drain node1 - new pods are moved to other nodes
kubectl cordon node1 - will make the node as un-schedulable
kubectl uncordon node1 - will make the ndoe schedulable


==> Taint a Node
kubectl taint node node01 key=value:effect [NoSchedule | NoExecute | PreferNoSchedule]
kubectl taint node node01 spray=mortein:NoSchedule

==>	Untaint a Node ( '-' char at the end)
kubectl taint node node01 key=value:effect-
kubectl taint node node01 spray=mortein:NoSchedule-

==> Labels

kubectl get nodes node01 --show-labels
kubectl label nodes node01 color=blue
kubectl get pods -l 'env in (dev,prod)' --show-labels

 
================
==>Namespace<==
================
kubectl create namespace web
kubectl label namespace/web app=web


================
==>Metrics<==
================
kubectl top po


=========
==>POD<==
=========

==> Create
kubectl run nginx --image=nginx -l key=value --restart=Never --dry-run -o yaml > nginx.yml

==> Create Temporary pod
kubectl run busybox --image=busybox -it --rm --restart=Never -- /bin/sh -c 'echo hello world'

==> set resources
kubectl set resources po nginx-prod -- limits=cpu=200m,memory=512Mi --requests=cpu=100m,memory=256Mi


==> show labels for pod
kubectl get pods --show-labels

==> Annotations
kubectl annotate pod nginx-dev-pod name=webapp
kubectl annotate pod nginx-prod-pod name=webapp

// Verify
kubectl describe po nginx-dev-pod | grep -i annotations
kubectl describe po nginx-prod-pod | grep -i annotations


================
==>Deployment<==
================

==>Create:
kubectl create deployment my-dep --image=nginx --replicas=3
-or-
kubectl create -f deployment-defn.yaml
-or- 
kubectl apply -f deployment-defn.yaml 
	

==>rollout upgrade and rollout undo:

kubectl get deployments
kubectl apply -f deployment-defn.yaml 
-or-
kubectl set image deployment/myapp-deployment nginx=nginx:1.9.1
-or-
kubectl --record deployment.apps/nginx-deployment set image deployment.v1.apps/nginx-deployment nginx=nginx:1.16.1
-or-
kubectl set image deployment/nginx-deployment nginx=nginx:1.16.1 --record

kubectl rollout status deployment/myapp-deployment
kubectl rollout history deployment/myapp-deployment
kubectl rollout undo deployment/myapp-deployment

=============
==>sidecar<==
=============

===============
==>Daemonset<==
===============


=================
==>statefulset<==
=================




=============
==>Service<==
=============


================
==>PV and PVC<==
================


	
=========================
==>Taint and Tolerance<==
=========================

==>Taint a Node

kubectl taint node node01 key=value:effect [NoSchedule | NoExecute | PreferNoSchedule]
kubectl taint node node01 spray=mortein:NoSchedule

==>Untaint a Node ( '-' char at the end)

kubectl taint node node01 key=value:effect-
kubectl taint node node01 spray=mortein:NoSchedule-
POD spec:

==>tolerations:
 - key: "key"
   operator: "Equal"
   value: "value"
   effect: "NoSchedule"
 
==>To see taints on node
 kubectl describe node node01 | grep -i taints
 

=========================
==>Labels and affinity<==
=========================

==> Labels
 kubectl get nodes node01 --show-labels
 kubectl label nodes node01 color=blue

==> Affinity set on pod spec
 spec:
   affinity:
     nodeAffinity:
       requiredDuringSchedulingIgnoredDuringExecution:
         nodeSelectorTerms:
         - matchExpressions:
           - key: kubernetes.io/e2e-az-name
             operator: In
             values:
             - e2e-az1
             - e2e-az2
       preferredDuringSchedulingIgnoredDuringExecution:
       - weight: 1
         preference:
           matchExpressions:
           - key: another-node-label-key
             operator: In
             values:
             - another-node-label-value



=============
==>Ingress<==
=============



===============
==>configmap<==
===============

===============
==>Utilities<==
===============

==> Jsonpath
kubectl get pods --all-namespaces -o jsonpath='{range.items[*].status.initContainerStatuses[*]}{.containerID}{"\n"}{end}' | cut -d/ -f3
kubectl -n management get pod,svc -o=jsonpath="{range .items[*]}{.metadata.name}{'\n'}"
kubectl get pod,svc -o jsonpath="{range .items[*]}{.metadata.name}{'\t'}{.metadata.namespace}{'\n'}"
JSONPATH='{range .items[*]}{@.metadata.name}:{range@.status.conditions[*]}{@.type}={@.status};{end}{end}' && kubectl get nodes -o jsonpath="$JSONPATH" | grep "Ready=True" > /opt/node-status
kubect1 get pods -o=jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.podIP}{"\n"}{end}'

==> using jquery
kubectl get nodes -o json | jq -r '.items[] | select(.spec.taints|not) | select(.status.conditions[].reason=="KubeletReady" and .status.conditions[].status=="True") | .metadata.name' | wc -l 

==> custom columns
kubectl get pods -o=custom-columns=image:.spec.containers[].image
kubectl get nodes -o customcolumns=NAME:.metadata.name,TAINTS:.spec.taints --no-headers

==> Sort
kubectl get pods --sort-by=.metadata.creationTimestamp
kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'
kubectl get pv --sort-by=.spec.capacity.storage
kubectl get events --sort-by=.metadata.creationTimestamp >test-file.log


==> Certificates
// Verify Public Key / Certificate 
fileOpenssl x509 -in certificate.crt -noout -text

// Verify Private Key
Openssl rsa -in “private-key” -check

// Verify CSR
Openssl req -text -noout -verify
==========================
==>role and rolebinding<==
==========================

==> role
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""] # "" indicates the core API group
  resources: ["pods"]
  verbs: ["get", "watch", "list"]

==> rolebinding to role
apiVersion: rbac.authorization.k8s.io/v1
# This role binding allows "jane" to read pods in the "default" namespace.
# You need to already have a Role named "pod-reader" in that namespace.
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
# You can specify more than one "subject"
- kind: User
  name: jane # "name" is case sensitive
  apiGroup: rbac.authorization.k8s.io
roleRef:
  # "roleRef" specifies the binding to a Role / ClusterRole
  kind: Role #this must be Role or ClusterRole
  name: pod-reader # this must match the name of the Role or ClusterRole you wish to bind to
  apiGroup: rbac.authorization.k8s.io
  
  
==> rolebinding to clusterrole
apiVersion: rbac.authorization.k8s.io/v1
# This role binding allows "dave" to read secrets in the "development" namespace.
# You need to already have a ClusterRole named "secret-reader".
kind: RoleBinding
metadata:
  name: read-secrets
  #
  # The namespace of the RoleBinding determines where the permissions are granted.
  # This only grants permissions within the "development" namespace.
  namespace: development
subjects:
- kind: User
  name: dave # Name is case sensitive
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io
========================================
==>clusterrole and clusterrolebinding<==
========================================

==> clusterrole

kubectl create clusterrole demo-clusterrole --verb=create --resource=Deployment,StatefulSet,DaemonSet --dry-run=client -o yaml > clusterrole.yaml
-or-
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  # "namespace" omitted since ClusterRoles are not namespaced
  name: secret-reader
rules:
- apiGroups: [""]
  #
  # at the HTTP level, the name of the resource for accessing Secret
  # objects is "secrets"
  resources: ["secrets"]
  verbs: ["get", "watch", "list"]

==> clusterrolebinding to clusterrole
kubectl create clusterrolebinding demo-role-bind --clusterrole=demo-clusterrole --serviceaccount=demo-namespace:demo-toke
-or-
apiVersion: rbac.authorization.k8s.io/v1
# This cluster role binding allows anyone in the "manager" group to read secrets in any namespace.
kind: ClusterRoleBinding
metadata:
  name: read-secrets-global
subjects:
- kind: Group
  name: manager # Name is case sensitive
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io

==> verify
# for users
kubectl auth can-i create deployments --as=demo-namespace:demo-token

# for service accounts
kubectl auth can-i create deployments --as=system:serviceaccount:demo-namespace:demo-token
=====================
==>Cluster upgrade<==
=====================


systemctl deamon reload 
systemctl restart kubelet

=============================
==>ETCD Backup and restore<==
=============================

==> details for etcdctl params
cat /etc/kubernetes/manifests/etcd.yaml

==> snapshot verify
ETCDCTL_API=3 etcdctl member list --endpoints=https://192.168.56.2:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key 


==> snapshot save
ETCDCTL_API=3 etcdctl --endpoints=https://[127.0.0.1]:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key snapshot save /opt/snapshot-pre-boot.db


==> snapshot restore

ETCDCTL_API=3 etcdctl  --data-dir=/var/lib/etcd-from-backup snapshot restore /opt/snapshot-pre-boot.db


      --advertise-client-urls=https://172.17.0.28:2379
      --cert-file=/etc/kubernetes/pki/etcd/server.crt
      --client-cert-auth=true
      --data-dir=/var/lib/etcd
      --initial-advertise-peer-urls=https://172.17.0.28:2380
      --initial-cluster=controlplane=https://172.17.0.28:2380
      --key-file=/etc/kubernetes/pki/etcd/server.key
      --listen-client-urls=https://127.0.0.1:2379,https://172.17.0.28:2379
      --listen-metrics-urls=http://127.0.0.1:2381
      --listen-peer-urls=https://172.17.0.28:2380
      --name=controlplane
      --peer-cert-file=/etc/kubernetes/pki/etcd/peer.crt
      --peer-client-cert-auth=true
      --peer-key-file=/etc/kubernetes/pki/etcd/peer.key
      --peer-trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt
      --snapshot-count=10000
      --trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt


==> status

ETCDCTL_API=3 	... snapshot status /backup.db -w table
====================
Troubleshooting

kubectl describe pod/node/service/pv/pvc/...
kubectl exec -it pod podname bash
kubectl get node <nodename/resourcename> -o yaml > node.yaml
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl get events --field-selector involvedObject.kind=Node
kubectl get events --field-selector type=Warning

======================================

==> Edit live pod/deployment, if already created. else it will create pod
kubectl apply 

==> kill and create pod/deployment
kubectl replace

kubectl apply -f
kubectl create -f	
kubectl run busybox --image=busybox --restart=Never --rm -it -- env > envpod.yaml
kubectl expose (-f FILENAME | TYPE NAME) [--port=port] [--protocol=TCP|UDP|SCTP] [--target-port=number-or-name] [--name=name] [--external-ip=external-ip-of-service] [--type=type]

The kubelet uses liveness probes to know when to restart a container. For example, liveness probes could catch a deadlock, where an application is running, but unable to make progress. Restarting a container in such a state can help to make the application more available despite bugs.
The kubelet uses readiness probes to know when a container is ready to start accepting traffic. A Pod is considered ready when all of its containers are ready. One use of this signal is to control which Pods are used as backends for Services. When a Pod is not ready, it is removed from Service load balancers.
The kubelet uses startup probes to know when a container application has started. If such a probe is configured, it disables liveness and readiness checks until it succeeds, making sure those probes don't interfere with the application startup. This can be used to adopt liveness checks on slow starting containers, avoiding them getting killed by the kubelet before they are up and running.


kubectl explain pod --recursive | less
kubectl explain pod --recursive | grep -A5 tolerations

kubect1 get endpoints

 

kubectl run --restart=Never --image=busybox static-busybox --dry-run -o yaml --command -- sleep 1000 > /etc/kubernetes/manifests/static-busybox.yaml

kubectl get nodes -o jsonpath='{.items[*].status.nodeInfo.osImage}' > /opt/outputs/nodes.txt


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


