- kube-lb
- kube-master
- kube-node-01
- kube-node-02

### Run on both servers (kube-master, kube-node-01, kube-node-02)
<pre>
sudo su
</pre>

<pre>
pvcreate /dev/sdb
vgcreate dockervg /dev/sdb
lvcreate -l 100%FREE -n dockerlv dockervg
mkfs.xfs /dev/mapper/dockervg-dockerlv
echo "/dev/mapper/dockervg-dockerlv /var/lib/docker xfs defaults 0 0" >> /etc/fstab
mkdir /var/lib/docker
mount -a
</pre>

<pre>
swapoff -a
sed -i '/ swap / s/\(.*\)$/#\1g' /etc/fstab
swapon -s
</pre>

<pre>
exit
</pre>

<pre>
cat << EOF | sudo tee /etc/modules-load.d/k8s.conf
br_netfilter
EOF

sudo lsmod | grep br_netfilter
sudo modprobe br_netfilter
</pre>

<pre>
cat << EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sudo sysctl --system
</pre>

<pre>
sudo apt-get install apt-transport-https ca-certificates \
curl gnupg-agent software-properties-common
</pre>

<pre>
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo \
apt-key add -
</pre>

<pre>
sudo add-apt-repository \
"deb [arch=amd64] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable"
</pre>

<pre>
sudo apt-get update
sudo apt-get install docker-ce=18.06.1~ce~3-0~ubuntu -y
</pre>

<pre>
sudo usermod -aG docker gean
</pre>

<pre>
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg \
| sudo apt-key add -
</pre>

<pre>
cat << EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF
</pre>

<pre>
sudo apt-get update
</pre>

<pre>
sudo apt install -y kubelet=1.14.3-00 kubeadm=1.14.3-00 \
kubectl=1.14.3-00
</pre>

<pre>
sudo kubeadm version
</pre>

# Cluster install
### Kube master
<pre>
sudo kubeadm --help
</pre>

<pre>
sudo kubeadm config images pull
</pre>

<pre>
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
</pre>

<pre>
mkdir -p $HOME/.kube
</pre>

<pre>
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
</pre>

<pre>
sudo chown $(id -u):$(id -g) $HOME/.kube/config
</pre>

<pre>
kubectl --help
</pre>

<pre>
kubectl get namespaces
</pre>

<pre>
kubectl get pods
kubectl get deployments
</pre>

<pre>
kubectl get services
</pre>

<pre>
kubectl get pods -n kube-system
</pre>

<pre>
kubectl get deployments -n kube-system
kubectl get services -n kube-system
</pre>

<pre>
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
kubectl get pods -n kube-system
</pre>

<pre>
sudo kubeadm token create --print-join-command --ttl 30m
sudo kubeadm token list
</pre>

### Nodes
<pre>
kubeadm join 192.168.120.41:6443 --token 0q9d9r.66vciohrh91ehjc5     --discovery-token-ca-cert-hash sha256:7ed2fc6130128e75295be63638c792761fdb0096893841acfd41057c7d575573
</pre>

### kube-master
<pre>
kubectl get nodes
kubectl get pods -n kube-system
kubectl describe node kube-node-01
kubectl describe node kube-node-02
</pre>