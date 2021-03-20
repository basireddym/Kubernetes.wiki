## 1. Auto completion:

	source <(kubectl completion bash)
	echo "source <(kubectl completion bash)" >> ~/.bashrc
	example: 
	kubectl [tab]
	kubectl run --[tab]
	kubectl get ns [tab]

## 2. Imperative commands 

## 3. kubectl resource aliases

	kubectl api-resources
	kubectl get po
	kubectl get cm
	kubectl get pv
	kubectl get pvc

## 4. Use tmux
	ctrl+b %  	(Split screen vertical) 
	ctrl+b "	(Split screen horizontal)
	ctrl+b <- | -> (Move between panes)
	ctrl+b x	(close pane)

## 5.  Use Help
	kubectl run --help
	kubectl run --help | more
	kubectl run --help | grep requests
	
## 6. Use cheatsheet
	https://kubernetes.io/docs/reference/kubectl/cheatsheet/

## 7. Generating Manifests
	kubectl run --image=nginx nginx --dry-run=client -o yaml > nginx.pod.yaml
	kubectl create deployment demo --image=nginx --dry-run=client > deploy.nginx.yaml

## 8. copy/paste/apply Manifests
	#cat << eof | kubectl apply -f -
	>[paste yaml contect here]
	>eof
	#cat << eof > file.yaml
	>[paste yaml contect here]
	>eof

## 9. Modify Resource using edit
	kubectl edit [resource] [name]
	kubectl edit pod nginx
	kubectl edit deployment app1

## 10. Tailing Logs
	kubectl logs [pod name] --follow
	example:
	kubectl run --image=busybox demo -- sh -c "while true; do date; sleep 3; done'
	kubectl logs demo --follow	

## 11. exec into
	kubectl exec -it [podname]  -- [cmd]
	kubectl exec -it [podname] -c [containername] -- [cmd]
	example:
	kubectl run --image=busybox bbox --sh -c 'echo here; sleep 3600'
	kubectl exec -it bbox -- sh
	kubectl exec -it bbox -c bbox -- sh

## 12. Set default editor
	KUBE_EDITOR="nano"

## 13. Details	
	kubectl explain pod --recursive | less
	kubectl explain pod --recursive | grep -A5 tolerations

## 14. aliases
	alias k=kubectl

## 15. export
	export doy="--dry-run=client -o yaml"

[Back to K8s home](https://github.com/basireddym/Kubernetes/wiki/)