# Welcome to the Kubernates_hands_on wiki!

# Installing Single Node K8 Cluster

## Prepare the node VM on Virtual Box

sudo apt update && sudo apt upgrade -y

## Step to disable swap memory as swap memory is designed to provide a mechanism to handle over flow of OS RAM with disk space. This could potentially conflict with K8 memory orchestration flows for containers and pods. 
sudo swapoff -a

sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

## Loading Kernal Modules for overlay filesystem and for IP tables to be used by the container run time.

sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF


cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system


## Installing the container run time.

sudo apt install -y containerd

sudo mkdir -p /etc/containerd

containerd config default | sudo tee /etc/containerd/config.toml >/dev/null

sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' \sudo apt-get update

sudo apt-get install -y apt-transport-https ca-certificates curl gpg

sudo mkdir -p -m 755 /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.34/deb/Release.key |
sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.34/deb/ /' |
sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update

sudo apt-get install -y kubelet kubeadm kubectl

sudo apt-mark hold kubelet kubeadm kubectl


/etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable containerd

sudo systemctl status containerd


## Install kubeadm, kubelet and kubectl

sudo apt-get update

sudo apt-get install -y apt-transport-https ca-certificates curl gpg

sudo mkdir -p -m 755 /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.34/deb/Release.key |
sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.34/deb/ /' |
sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update

sudo apt-get install -y kubelet kubeadm kubectl

sudo apt-mark hold kubelet kubeadm kubectl


## Initialize the Kubernetes control plane

sudo kubeadm init --pod-network-cidr=10.244.0.0/16

You will get output command as following for joining the nodes to cluster.
kubeadm join 10.0.2.15:6443 --token p85cjx.av9alpismieahof8 \
        --discovery-token-ca-cert-hash sha256:ef91cda784198cc65356e52bc8d9a2ee24ecc712d9c4fd70981a4d54fdef96e4

## Setup kubctl

mkdir -p $HOME/.kube

sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

sudo chown $(id -u):$(id -g) $HOME/.kube/config



## Check cluster status 

root@installer-VirtualBox:~# kubectl get nodes
NAME                   STATUS     ROLES           AGE    VERSION
installer-virtualbox   NotReady   control-plane   3m9s   v1.34.11

It will show not ready as we have not done CNI configuration yet.

## Install now the CNI plugin.

kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml


## For single node setup remove the node taint for workload scheduling.





