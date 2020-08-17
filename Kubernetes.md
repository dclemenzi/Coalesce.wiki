https://kubernetes.io/docs/reference/kubectl/cheatsheet/

# Context 
    kubectl config set-context --current --namespace=rook-ceph
    kubectl config current-context

# Scheduling
    kubectl cordon my-node                                                # Mark my-node as unschedulable
    kubectl drain my-node                                                 # Drain my-node in preparation for maintenance
    kubectl uncordon my-node  

# View Nodes / Pods
kubectl get pod -o=custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName --all-namespaces

# View iptables NAT table 
sudo iptables -t nat -vxnL 

# View cluster-ip rule in iptables 
sudo iptables -t nat -vxNL | grep <cluster-ip> -A10 -B10 

# Linux watch pods every .1 seconds 
watch -n.1 "oc get pods" 

# Kubernetes watch pods 
oc get pods -w 

# Debugging 
oc get pods --v=10 

# View NodePort on host 
sudo ss -ntlp | grep <node-port>

# Get Yaml

    kubectl get pv pvc-6313e7ce-639e-4599-a5b4-c8f2ce2d277b -o yaml

# List all Containers
    
    kubectl get pods -A -o jsonpath="{..image}" |tr -s '[[:space:]]' '\n' |sort |uniq -c