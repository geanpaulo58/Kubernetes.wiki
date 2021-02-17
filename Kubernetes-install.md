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
sudo usermod -aG docker suporte
</pre>

<pre>
sudo vim /etc/fstab
....
#/dev/mapper/centos-swap swap swap defaults 0 0
</pre>

<pre>
sudo swapoff -a
</pre>

<pre>
sudo swapon -s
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

