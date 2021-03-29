|Role|FQDN|IP|OS|RAM|CPU|
|------|-------------------------|----------|------|-|-|
|Master|k8s-ctrl-pl-00.example.com|192.0.2.10|CentOS|4|2|
|Master|k8s-ctrl-pl-01.example.com|192.0.2.12|CentOS|4|2|
|Master|k8s-ctrl-pl-02.example.com|192.0.2.12|CentOS|4|2|
|Worker|k8s-worker-01.example.com|192.0.2.20|CentOS|4|2|
|Worker|k8s-worker-01.example.com|192.0.2.21|CentOS|4|2|

<pre>
sudo yum install vim wget curl telnet rsync screen yum-utils lvm2
sudo yum install device-mapper-persistent-data nfs-utils
</pre>

<pre>
sudo pvcreate /dev/sda
sudo vgcreate dockervg /dev/sda
sudo lvcreate -l 100%FREE -n dockerlv dockervg
sudo mkfs.xfs /dev/mapper/dockervg-dockerlv
sudo su
echo "/dev/mapper/dockervg-dockerlv /var/lib/docker xfs defaults 0 0" >> /etc/fstab
exit

sudo mkdir /var/lib/docker
sudo mount -a
</pre>

<pre>
sudo su
swapoff -a
sed -i '/ swap / s/\(.*\)$/#\1g' /etc/fstab
swapon -s
exit
</pre>

<pre>
sudo lsmod | grep br_netfilter

cat << EOF | sudo tee /etc/modules-load.d/k8s.conf
br_netfilter
EOF

sudo modprobe br_netfilter
sudo lsmod | grep br_netfilter
</pre>

<pre>
sudo cat << EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF

sudo sysctl --system
</pre>

<pre>
/etc/hosts
192.168.120.51  k8s-master-01.example.com       k8s-master-01
192.168.120.52  k8s-master-02.example.com       k8s-master-02
192.168.120.53  k8s-master-03.example.com       k8s-master-03
192.168.120.54  k8s-node-01.example.com k8s-node-01
192.168.120.55  k8s-node-02.example.com k8s-node-02
</pre>

<pre>
sudo systemctl disable firewalld
sudo systemctl stop firewalld
</pre>

<pre>
sudo setenforce 0
sudo sed -i s/^SELINUX=.*$/SELINUX=disabled/ /etc/selinux/config
</pre>

<pre>
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install docker-ce-19.03.9-3.el7.x86_64
</pre>

[Other versions](https://download.docker.com/linux/centos/7/x86_64/stable/Packages/)
<pre>
sudo systemctl start docker
sudo systemctl enable docker
</pre>

<pre>
sudo echo exclude=docker* containerd* >> /etc/yum.conf
</pre>

<pre>
sudo usermod -aG docker gean
</pre>
