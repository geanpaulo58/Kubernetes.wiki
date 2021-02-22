- kube-lb
- kube-master
- kube-node-01
- kube-node-02

Run on both servers
<pre>
sudo apt-get install apt-transport-https ca-certificates \
curl gnupg-agent software-properties-common
</pre>

Run on both servers
<pre>
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo \
apt-key add -
</pre>

Run on both servers
<pre>
sudo add-apt-repository \
"deb [arch=amd64] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable"
</pre>

Run on both servers
<pre>
sudo apt-get update
sudo apt-get install docker-ce=18.06.1~ce~3-0~ubuntu -y
</pre>

Run on both servers
<pre>
sudo usermod -aG docker gean
</pre>

Run on both servers
<pre>
sudo vim /etc/fstab
....
#/dev/mapper/centos-swap swap swap defaults 0 0
</pre>

Run on both servers
<pre>
sudo swapoff -a
</pre>

Run on both servers
<pre>
sudo swapon -s
</pre>

Run on both servers
<pre>
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg \
| sudo apt-key add -
</pre>

Run on both servers
<pre>
cat << EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF
</pre>

Run on both servers
<pre>
sudo apt-get update
</pre>

Run on both servers
<pre>
sudo apt install -y kubelet=1.14.3-00 kubeadm=1.14.3-00 \
kubectl=1.14.3-00
</pre>

Run on both servers
<pre>
sudo kubeadm version
</pre>

# Cluster install
Kube master
<pre>
sudo kubeadm --help
</pre>

Kube master
<pre>
sudo kubeadm config images pull
</pre>

Kube master
<pre>
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
</pre>

Kube master
<pre>
mkdir -p $HOME/.kube
</pre>

Kube master
<pre>
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
</pre>

Kube master
<pre>
sudo chown $(id -u):$(id -g) $HOME/.kube/config
</pre>

Kube master
<pre>
kubectl --help
</pre>

Kube master
<pre>
kubectl get namespaces
</pre>

Kube master
<pre>
kubectl get pods
kubectl get deployments
</pre>

Kube master
<pre>
kubectl get services
</pre>

Kube master
<pre>
kubectl get pods -n kube-system
</pre>

Kube master
<pre>
kubectl get deployments -n kube-system
kubectl get services -n kube-system
</pre>