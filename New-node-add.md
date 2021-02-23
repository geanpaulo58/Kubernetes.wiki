### Kube-master
<pre>
sudo kubeadm token create --print-join-command --ttl 30m
sudo kubeadm token list
</pre>

### Kube-node
<pre>
sudo kubeadm join 192.168.120.41:6443 --token < TOKEN_GERADO > \
--discovery-token-ca-cert-hash < DISCOVERY_TOKEN_GERADO > \
--ignore-preflight-errors=all
</pre>

### Kube-master
<pre>
kubectl get nodes
kubectl get pods -n kube-system
kubectl describe node < NEW-NODE >
</pre>