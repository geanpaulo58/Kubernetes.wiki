<pre>
kubectl get pods --all-namespaces
</pre>

<pre>
kubectl describe node kube-node-01 \
| grep IPv4IPIPTunnelAddr
</pre>

<pre>
kubectl run pod1 --generator=run-pod/v1 \
--image=alpine --restart Never -- /bin/sleep 999999
</pre>

<pre>
kubectl run pod2 --generator=run-pod/v1 \
--image=alpine --restart Never -- /bin/sleep 999999
</pre>

<pre>
kubectl get pods -o wide
kubectl exec -it pod1 -- ifconfig eth0
kubectl exec -it pod2 -- ifconfig eth0
</pre>

<pre>
kubectl exec -it pod1 -- ping -c4 <IP_POD2>
kubectl exec -it pod2 -- ping -c4 <IP_POD1>
</pre>

<pre>
kubectl delete pod pod1
kubectl delete pod pod2
</pre>

<pre>
kubectl get pods
</pre>