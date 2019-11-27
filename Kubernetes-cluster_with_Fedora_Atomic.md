# Kubernetes cluster with fedora Atomic

Project Atomic provides a platform to deploy and manage containers on bare-metal, virtual, or cloud-based servers. Project Atomic hosts are designed to be minimal hosts focused on the delivery of container services. Project Atomic hosts ship with Docker, Flannel, and Kubernetes to build clusters for container based services. Docker provides the container runtime, Flannel provides overlay networking, and Kubernetes provides scheduling and coordination of containers on hosts.

We will configure:

- Flannel to provide overlay networks
 - Docker to use Flannel bridges
 - Kubernetes to schedule Docker containers
 - Service pods to run on the Atomic cluster

![kubernet cluster](kube.jpg)
## Atomic cluster concepts

Clusters of Atomic hosts under control of a Kubernetes master server is the expected operating arrangement of an Atomic environment. Kubernetes distributes and orchestrates the construction of pods on the Atomic hosts. Pods are collections of docker containers that logically separate services in an application. The principle of single responsibility is an important design pattern when looking at building scalable applications with Kubernetes.

**Flannel** provides a distributed, tunneled overlay network for Atomic hosts. This overlay network is used for inter-container networking only, while a **Kubernetes proxy service** provides for service level access to the host IP space. **Etcd** is used to distribute configurations for both Kubernetes and Flannel.

_One host should be nominated to be the Atomic Kubernetes master server_, with the other Atomic hosts providing node container services. Since Kubernetes and Flannel use etcd as the distributed store, multiple Atomic clusters would need to replicate a complete cluster to separate workloads. For this guide, we’re using 1 master host and 4 nodes in the cluster.

## Preparing

### Workstation

The `kubectl` binary must be installed.

```C
# which kubectl
/usr/local/bin/kubectl
```

### Nodes

- We need at least 4 nodes
- Many Getting-started-guides make a distinction between the master node and regular nodes. This is not strictly necessary
- Nodes will need to run some version of Linux with the x86_64 architecture
- Apiserver and etcd together are fine on a machine with 1 core and 1GB RAM 


### Network

Kubernetes allocates an IP address to each pod. When creating a cluster, you need to allocate a block of IPs for Kubernetes to use as Pod IPs. The simplest approach is to allocate a different block of IPs to each node in the cluster as the node is added. A process in one pod should be able to communicate with another pod using the IP of the second pod. 

#### overlay network and network plugin

Kubernetes supports the [CNI](https://github.com/containernetworking/cni) network plugin interface. The two more common solutions are [Calico](http://docs.projectcalico.org/) and [Flannel](https://github.com/coreos/flannel).

#### select an address range for the Pod IPs.

##### IP address basics

- Class A

If the first bit of an IPv4 address is "0", this means that the address is part of class A. This means that any address from 0.0.0.0 to 127.255.255.255 is in class A. Our Infomaniak addresses (83.166.150.230 & all) are class A 

- Reserved Private Ranges

One of the most useful reserved ranges is the loopback range specified by addresses from 127.0.0.0 to 127.255.255.255. This range is used by each host to test networking to itself. Typically, this is expressed by the first address in this range: 127.0.0.1. For class A addresses, the addresses from 10.0.0.0 to 10.255.255.255 are reserved for private network assignment. This is our case with 10.52.XX.YY . 

- CIDR Notation

A system called Classless Inter-Domain Routing, or CIDR, was developed as an alternative to traditional subnetting. For example, we could express the idea that the IP address `192.168.0.15` is associated with the `netmask 255.255.255.0` by using the CIDR notation of `192.168.0.15/24`. This means that the **first 24 bits of the IP address** given are considered significant for the network routing.

##### Address range

1- select an address range for the Pod IPs.

We will use 10.52.0.0/24 as the range for the cluster 

2- a static IP for master node

`83.166.154.71`. We will Call this `MASTER_IP`.

Enable ipv4 forwarding sysctl, 

```C
# sysctl net.ipv4.ip_forward 
net.ipv4.ip_forward = 1
```

### Cluster Naming

We call it `tth`- We call it  `CLUSTER_NAME`

### Software Binaries

`etcd, docker, kubelet, kube-proxy, kube-apiserver, kube-controller-manager, kube-scheduler`
Fedora’s Kubernetes is packaged in three rpms: 
- kubernetes-node (containing the kubelet and kube-proxy)
- kubernetes-master (containing the scheduler, controller-manager, and apiserver)
- kubernetes-client (containing the kubectl cli). Each of master and node components is managed by a systemd service file included in the rpms.

We need to install these packages.

### Security Models

Access the apiserver using HTTPS: use https with certs, and credentials for user. This is the recommended approach.

### Certs

- The master needs a cert to act as an HTTPS server.
-  The kubelets optionally need certs to identify themselves as clients of the master, and when serving its own API over HTTPS.

We need to generate a root cert and use that to sign the master, kubelet, and kubectl certs

#### Easy-rsa 3

- install the rpm package in the master node
- [Initialize](https://github.com/OpenVPN/easy-rsa/blob/v3.0.5/README.quickstart.md) with the [easyrsa init-pki](https://wiki.archlinux.org/index.php/Easy-RSA) command. We can't use original location `/usr/share/easy-rsa/3` as `/usr/` is read only.

**PKI** is for Public Key Infrastructure.

```C
#  cp -r /usr/share/easy-rsa/3/ /etc/easyrsa
# cd /etc/easyrsa
# export EASYRSA=$(pwd)

initialize
#  easyrsa init-pki
init-pki complete; you may now create a CA or requests.
Your newly created PKI dir is: /etc/easyrsa/pki

generate CA
# MASTER_IP=83.166.154.71
# easyrsa --batch "--req-cn=${MASTER_IP}@`date +%s`" build-ca nopass
.....
writing new private key to '/etc/easyrsa/pki/private/ca.key.OryjkCnK4a'
```

_**NOTE**_ : we add a line in `/etc/profile.d/custom-profile.sh`:

`export EASYRSA=/etc/easyrsa`

## Building the cluster master

### Local Docker registry

#### manually

To pass environment variables to docker , we use a config file `/etc/docker/env.list` with these variables inside:

```C
/etc/docker/env.list
--------------------------
REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY=/var/lib/registry
REGISTRY_PROXY_REMOTEURL=https://registry-1.docker.io
```
 
 We open port 5000 in our `iptables` and allow it to SElinux with ` semanage port -a -t http_port_t -p tcp 5000`.
 Then we run the command:
 
```C
 # docker run  -d -p 5000:5000 --restart always \
-v /var/lib/local-registry:/var/lib/registry \
--env-file /etc/docker/env.list \
--name local-registry registry:2
```

Verify:

```C
# docker ps 
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
20e0eba801de        registry:2          "/entrypoint.sh /e..."   6 seconds ago       Up 4 seconds        0.0.0.0:5000->5000/tcp   local-registry
```

create needed directory and its SElinux context:

```C
# mkdir -p /var/lib/local-registry
# chcon -Rvt svirt_sandbox_file_t /var/lib/local-registry
```

#### docker-distribution

Install `docker-distribution` package. Start and enable the service.

Then, tag images:

```C
# docker images
REPOSITORY    TAG         IMAGE ID      CREATED          VIRTUAL
SIZE
dbforweb      latest      c29665465a6c  4 minutes ago    556.2 MB
webwithdb     latest      80e7af79c507  14 minutes ago   405.6 MB
# docker tag c29665465a6c localhost:5000/dbforweb
# docker push localhost:5000/dbforweb
# docker tag 80e7af79c507 localhost:5000/webwithdb
# docker push localhost:5000/webwithdb
```


### Configuring Kubernetes master

#### Configure etcd

We’re using a single **etcd server**, we just need to listen for client connections, then enable and start the daemon with all the rest of the Kubernetes services. For simplicity, we’ll have etcd listen on all IP addresses. The official port for etcd clients is `2379`, but we’ll add `4001` as well since that was widely used in guides to this point.

- install `etcd` package

- Verify these ports are allowed by Iptables and SElinux.

```C
# semanage port -l | grep 2379               
146:http_port_t                    tcp      2379, 80, 81, 443, 488, 8008, 8009, 8443, 9000
# semanage port -l | grep 2380
146:http_port_t                    tcp      2380, 2379, 80, 81, 443, 488, 8008, 8009, 8443, 9000
```

- edit the `/etc/etcd/etcd.conf` configuration file

```C
ETCD_LISTEN_CLIENT_URLS="http://0.0.0.0:2379,http://0.0.0.0:4001"
ETCD_ADVERTISE_CLIENT_URLS="http://10.52.20.96:2379,http://10.52.20.96:4001"
```

#### Generating certificates

We will follow the [method](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#easyrsa) from upstream Kubernetes: [easy-rsa](#easy-rsa-3).

```C
initialize
# cd /etc/easyrsa
# export EASYRSA=$(pwd)
#  easyrsa init-pki

generate a CA
# MASTER_IP=83.166.154.71
# easyrsa --batch "--req-cn=${MASTER_IP}@`date +%s`" build-ca nopass
Generating a 2048 bit RSA private key
..................+++
................................................+++
writing new private key to '/etc/easyrsa/pki/private/ca.key.mF5dWmLR2C'

Generate server certificate and key
# easyrsa --subject-alt-name="IP:${MASTER_IP}" build-server-full server nopass

Copy pki/ca.crt, pki/issued/kubernetes-master.crt, and pki/private/kubernetes-master.key to /etc/kubernetes/certs
# mkdir /etc/kubernetes/certs
# for i in {pki/ca.crt,pki/issued/server.crt,pki/private/server.key}; do cp $i /etc/kubernetes/certs; done
# chown -R kube:kube /etc/kubernetes/certs
```

_**NOTE**_ : if a certificate has already been issued, first run `easyrsa init-pki` and confirm the removal.

#### Configure services

For Kubernetes, there’s a few config files in `/etc/kubernetes` we need to set up for this host to act as a master. First off is the general config file used by all of the services. Then we’ll add service specific variables to those service config files.

```C
#  ls -al /etc/kubernetes
drwxr-xr-x.  2 kube kube   56 Jul  7 16:46 certs/
-rw-r--r--.  1 root root  773 Jul  7 15:51 apiserver
-rw-r--r--.  1 root root  655 Jul  7 15:51 config
-rw-r--r--.  1 root root  189 Jul  7 15:51 controller-manager
-rw-r--r--.  1 root root  111 Jul  7 15:51 scheduler
```

##### Common service configurations

```C
# vim /etc/kubernetes/config
# Comma separated list of nodes in the etcd cluster
KUBE_ETCD_SERVERS="--etcd_servers=http://10.52.20.96:2379"

# How the controller-manager, scheduler, and proxy find the kube-apiserver
KUBE_MASTER="--master=http://10.52.20.96:8080"
```

#### Apiserver service configuration

The apiserver needs to be set to listen on all IP addresses, instead of just localhost.

```C
# vim /etc/kubernetes/apiserver

# The address on the local server to listen to.
KUBE_API_ADDRESS="--insecure-bind-address=0.0.0.0"
```












## Resources

- [Project Atomic](http://www.projectatomic.io/docs/gettingstarted/)
- [Kubernetes from scratch](https://kubernetes.io/docs/setup/scratch/)
- [Understand subnets and CIDR](https://www.digitalocean.com/community/tutorials/understanding-ip-addresses-subnets-and-cidr-notation-for-networking)
- [Kubernetes the hard way](https://github.com/kelseyhightower/kubernetes-the-hard-way)
- [setup HA kubernetes cluster](https://developer.epages.com/blog/tech-stories/how-to-setup-a-ha-kubernetes-cluster-etcd-cluster-with-ssl/)
- [Kubeadm on Fedora coreos](https://jebpages.com/2019/02/25/installing-kubeadm-on-fedora-coreos/)
