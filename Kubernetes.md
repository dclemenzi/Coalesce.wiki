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