# Rancher cluster

<!-- TOC -->

- [Rancher-cluster](#rancher-cluster)
    - [Hosts](#hosts)
    - [Loadbalancer and reverse proxy](#loadbalancer-and-reverse-proxy)
            - [Loadbalancing](#loadbalancing)
            - [Reverse proxy](#reverse-proxy)
        - [Configure load balancer](#configure-load-balancer)
            - [Hostname](#hostname)
            - [NGINX Reverse Proxy](#nginx-reverse-proxy)
        - [Set up DNS](#set-up-dns)
    - [RKE](#rke)
    - [Configure Self-Signed certificate](#configure-self-signed-certificate)
        - [manually](#manually)
        - [Check cert validation](#check-cert-validation)
        - [Use certificate with Rancher](#use-certificate-with-rancher)
        - [Troubleshoot](#troubleshoot)
    - [Cluster configuration files](#cluster-configuration-files)
        - [Content](#content)
        - [Environment variable](#environment-variable)
            - [Alias](#alias)
    - [debug](#debug)
        - [log into pod](#log-into-pod)
    - [Resources](#resources)

<!-- /TOC -->

---------

All the below steps follow the official [Rancher installation document](https://rancher.com/docs/rancher/v2.x/en/installation/ha-server-install/). Our installation will use an external TCP/layer 4 Load Balancer with 3 nodes, each one having both `etcd/worker/control` roles. This allows us to have a [High Availability](https://www.digitalocean.com/community/tutorials/what-is-high-availability) server.

![Rancher cluster](rancher2ha.svg)

## Hosts


All our hosts, or _cluster nodes_ are Linux VM with [Fedora Atomic](https://www.projectatomic.io/) installed.

High availability TCP/layer 4 need at least this machines:

- 3 **etcd** nodes
- 2 **conrol** nodes
- 1 **worker** node. This one is called **master** in some documents.

They all can `ssh` each others on port 42660. 

### Clean containers

Be sure each host is perfectly clean. To achieve this, run the following [script](https://gist.github.com/superseb/06539c6dcd377e118d72bfefdd444f81), or this one (lighter version):

```C
/root/bin/cleandocker.sh
----------------------------------

docker rm -f $(docker ps -qa)
docker volume rm $(docker volume ls -q)
cleanupdirs=(/var/lib/etcd /etc/kubernetes /etc/cni /opt/cni /var/lib/cni /var/run/calico /var/etcd/backups)
for dir in ${cleanupdirs[@]}; do
  echo "Removing $dir"
  rm -rf $dir
done
docker system prune -a
mkdir /etc/cni /opt/cni
chcon -Rt svirt_sandbox_file_t /etc/cni
chcon -Rt svirt_sandbox_file_t /opt/cni
```

Restart `docker.service` and `iptables.service` after the cleaning.

### Iptables

Disable firewalld and mask it:

```C
# systemctl stop firewalld
# systemctl disable firewalld
# systemctl mask firewalld
Created symlink from /usr/lib/systemd/system/firewalld.service to /dev/null.
```

The complete list of needed ports is shown [here](https://github.com/rancher/rke/issues/212#issuecomment-356566698)

### Selinux

We _enforced_ SElinux on our nodes.

```C
# sestatus
SELinux status:                 enabled
SELinuxfs mount:                /sys/fs/selinux
SELinux root directory:         /etc/selinux
Loaded policy name:             targeted
Current mode:                   enforcing
Mode from config file:          enforcing
Policy MLS status:              enabled
Policy deny_unknown status:     allowed
Memory protection checking:     actual (secure)
Max kernel policy version:      31
```

- needed by SELinux

```C
# mkdir /opt/cni /etc/cni
# chcon -Rt svirt_sandbox_file_t /etc/cni
# chcon -Rt svirt_sandbox_file_t /opt/cni
# semanage port -a -t http_port_t -p tcp 2380
# semanage port -a -t http_port_t -p tcp 2379
# semanage port -a -t http_port_t -p tcp 6443
# semanage fcontext -m -t container_var_run_t /var/run/docker.sock 
# restorecon -vF /var/run/docker.sock
```

Please refer to the [Hardened](https://github.com/gabx/thetradinghall/wiki/Hardened) wiki for more details about SElinux and [Red hat documentation](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux_atomic_host/7/html/container_security_guide/docker_selinux_security_policy).


## Loadbalancer and reverse proxy

[Reverse proxy servers and load balancers](https://www.nginx.com/resources/glossary/reverse-proxy-vs-load-balancer/) are components in a client-server computing architecture. Both act as intermediaries in the communication between the clients and servers, performing functions that improve efficiency.

The basic definitions are simple:

- A reverse proxy accepts a request from a client, forwards it to a server that can fulfill it, and returns the server’s response to the client.
 - A load balancer distributes incoming client requests among a group of servers, in each case returning the response from the selected server to the appropriate client.
 
_**NOTE**:_

- Loadbalancer **Layer-4/Layer-7**: Layer-4 load balancer allows you to forward both HTTP and TCP traffic, when Layer-7 only forwards HTTP and HTTPS traffic. 



#### Loadbalancing

Load balancers are most commonly deployed when a site needs multiple servers because the volume of requests is too much for a single server to handle efficiently. Deploying multiple servers also eliminates a single point of failure, making the website more reliable. Most commonly, the servers all host the same content, and the load balancer’s job is to distribute the workload in a way that makes the best use of each server’s capacity, prevents overload on any server, and results in the fastest possible response to the client.

#### Reverse proxy

We can think of the reverse proxy as a website’s “public face.” Its address is the one advertised for the website, and it sits at the edge of the site’s network to accept requests from web browsers and mobile apps for the content hosted at the website.

benefits are:

- Increased security
- Increased scalability and flexibility
- web acceleration

### Configure load balancer

Load balancing is a method to distribute workloads across multiple computing resources.

 Load balancing across multiple application instances is a commonly used technique for optimizing resource utilization, maximizing throughput, reducing latency, and ensuring fault-tolerant configurations.
It is possible to use nginx as a very efficient HTTP load balancer to distribute traffic to several application servers and to improve performance, scalability and reliability of web applications with nginx. 

We will thus  be using [Nginx](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/) as our [Layer 4 Load Balancer](https://www.nginx.com/resources/glossary/layer-4-load-balancing/) (TCP) Nginx will forward all connections to one of your Rancher nodes. In this configuration, the load balancer is positioned in front of your Linux hosts. The load balancer can be any host that you have available that’s capable of running Nginx.

**!! WARNING !!: do not use one of our Rancher nodes as the load balancer. **

We will install Nginx on **Dahlia**. The machine is a fedora server.

#### Hostname

Nginx Ingress Controller exposes the external IP of all nodes that run the Nginx Ingress Controller. You can do either of the following:

1 - Configure your own DNS to map (via A records) your domain name to the IP addresses exposes by the Layer-7 load balancer.

2 - Ask Rancher to generate an *xip.io host name* for your ingress rule. Rancher will take one of your exposed IPs, say a.b.c.d, and generate a host name ..a.b.c.d.xip.io.

The benefit of using* xip.io* is that you obtain a working entrypoint URL immediately after you create the ingress rule. Setting up your own domain name, on the other hand, requires you to configure DNS servers and wait for DNS to propagate.



4 - define passive Health Checks

When NGINX considers a server unavailable, it temporarily stops sending requests to the server until it is considered active again. The following parameters to the server directive configure the conditions under which NGINX considers a server unavailable:

 - max_fails – Sets the number of consecutive failed attempts after which NGINX marks the server as unavailable.
  - fail_timeout – Sets the time during which the number of failed attempts specified by the max_fails parameter must happen for the server to be considered unavailable, and also the length of time that NGINX considers the server unavailable after it is marked so.


Below configuration file is for a simple Nginx load balancer with least-connected and HTTPS enabled. Least-connected allows controlling the load on application instances more fairly in a situation when some of the requests take longer to complete. 



Test configuration file: `# nginx -c /etc/nginx/nginx.conf -t`

Reload configuration : `# nginx -s reload`

#### NGINX Reverse Proxy

https://www.digitalocean.com/community/tutorials/understanding-nginx-http-proxying-load-balancing-buffering-and-caching

[Proxying](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/) is typically used to distribute the load among several servers, seamlessly show content from different websites, or pass requests for processing to application servers over protocols other than HTTP.



### Set up DNS

Log into our [DNS server](https://dns.he.net/) and create a DNS A record that points to the IP address of our load balancer.

Test:

```C
$ nslookup rancher.thetradinghall.com
Server:		192.168.1.254
Address:	192.168.1.254#53

Non-authoritative answer:
Name:	rancher.thetradinghall.com
Address: XXXXXX
```

## RKE

## Configure Self-Signed certificate

To connect with HTTPS to a server, that server needs to have a valid SSL certificate. For this to work the certificate, or the authority that issued the certificate needs to be trusted by the server. Usually, certificates used in production environments are issued by Root Certificate Authorities, that are trusted by all major operating systems. But to reduce costs, non-productive environments and internal servers usually use self-signed certificates, or internal Root Certificate Authorities.

To make HTTPS requests to servers that use certificates that aren't already trusted by the operating system, the certificate or Root CA certificate needs to be manually [installed in the server](https://success.outsystems.com/Support/Enterprise_Customers/Installation/Install_a_trusted_root_CA__or_self-signed_certificate).

- Certificate must be in [PEM](https://rancher.com/docs/rancher/v2.x/en/installation/ha-server-install/#pem) format.
- Certificate must be [64 base encoded](https://rancher.com/docs/rancher/v2.x/en/installation/ha-server-install/#base64)

### Script

The [cert](https://gist.github.com/superseb/ce1f544eed8e793ad862c9bcfe3d19fe) script automize the cert creation process.


### manually

The method is explained in the HOWTO file.



### Check cert validation

Some commands may help to solve [ssl troubleshoots](http://movingpackets.net/2015/03/16/five-essential-openssl-troubleshooting-commands/).

Below is a command to verify our cert validation:

```C
 openssl s_client -showcerts -connect rancher.thetradinghall.com:443
...
    Verify return code: 0 (ok)
```

Below command verify the certificate is correct:

```C
# openssl verify -CAfile myCAcert.pem rancher.thetradinghall.com.crt.pem 
rancher.thetradinghall.com.crt.pem: OK
```

The [Online SSL checker](https://www.sslshopper.com/ssl-checker.html) website can be used too.

### Use certificate with Rancher

By default, [Rancher 2.0](https://medium.com/@superseb/ssl-tls-options-for-rancher-2-0-dca483a7070d) will generate a self-signed certificate and use it on port 443

### Troubleshoot

When running above command, you may have this error:

```C
ERRO[0198] Failed to get job complete status: <nil>    
WARN[0198] Failed to deploy addon execute job [rke-user-includes-addons]: Failed to get job complete status: <nil>
```

This tells you one job [failed to get complet status](https://rancher.com/docs/rancher/v2.x/en/installation/troubleshooting-ha/job-complete-status/). So run the following command with the job cited above:

```C
kubectl --kubeconfig etc/kube_config_rancher-cluster.yml logs -l job-name=rke-user-addon-deploy-job -n kube-system
....
Error from server (BadRequest): error when creating "/etc/config/rke-user-addon.yaml": Secret in version "v1" cannot be handled as a Secret: v1.Secret: 
```
This ouput tells our certificate contains an error. 

## Cluster configuration files

### Content

We will have at least two clusters: rancher and TTH. To manage these cluster from our workstation with the `kubectl` command, we need [configuration files](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/#set-the-kubeconfig-environment-variable), sometimes called `kubeconfig` file.

**A configuration file describes clusters, users, and contexts**.

The `kube_config_rancher-cluster.yml` created after the creation of the rancher cluster is a cluster configuration file. The content is rather similar to the `kubeconfig` file downloaded from Rancher UI when visiting the cluster dashboard.
These configuration files are placed in `/developement/rancher/kubeconfig` directory. The `config-global` is for both Rancher and TTH. As we manage more than one cluster, we need to give some option to `kubectl` command to tell which cluster.

```C
# kubectl --kubeconfig config-local get nodes
NAME             STATUS    ROLES                      AGE       VERSION
83.166.144.84    Ready     controlplane,etcd,worker   3d        v1.10.1
83.166.150.230   Ready     controlplane,etcd,worker   3d        v1.10.1
83.166.154.37    Ready     controlplane,etcd,worker   3d        v1.10.1
# kubectl --kubeconfig config-tth get nodes 
NAME       STATUS    ROLES          AGE       VERSION
control1   Ready     controlplane   3d        v1.10.5
etcd1      Ready     etcd           3d        v1.10.5
worker     Ready     worker         3d        v1.10.5
```

### Environment variable

The `$KUBECONFIG` environment variable is a list of paths to configuration files. By default, on our workstation, `~/.kube` directory is the place for these files, but they are in `/developement/rancher/kubeconfig` directory. We edited `/etc/profile` and exported `$KUBECONFIG` variable.

#### Alias

For convenience, we have created two root aliases defined in `/root/.config/zsh/zshrc.d/02_alias`:

```C
alias kube-rancher='kubectl --kubeconfig /developement/rancher/kubeconfig/config-local'
alias kube-tth='kubectl --kubeconfig /developement/rancher/kubeconfig/config-tth'
```

 


## debug

[This page](https://rancher.com/docs/rancher/v2.x/en/installation/troubleshooting-ha/generic-troubleshooting/) contains general commands to run and test the cluster.

```C
# kubectl --kubeconfig etc/kube_config_rancher-cluster.yml get nodes 
NAME             STATUS    ROLES          AGE       VERSION
83.166.144.84    Ready     etcd           51m       v1.10.1
83.166.150.230   Ready     worker         51m       v1.10.1
83.166.154.37    Ready     controlplane   51m       v1.10.1
# kubectl --kubeconfig etc/kube_config_rancher-cluster.yml get pods --all-namespaces 
NAMESPACE       NAME                                    READY     STATUS    RESTARTS   AGE
cattle-system   cattle-859b6cdc6b-l9twr                 1/1       Running   0          51m
ingress-nginx   default-http-backend-564b9b6c5b-pdlsn   1/1       Running   0          51m
ingress-nginx   nginx-ingress-controller-8d4rj          1/1       Running   0          51m
ingress-nginx   nginx-ingress-controller-v8j7l          1/1       Running   0          51m
kube-system     canal-6qsfx                             3/3       Running   0          51m
kube-system     canal-8qtqp                             3/3       Running   0          51m
kube-system     canal-rgfsf                             3/3       Running   0          51m
kube-system     kube-dns-5ccb66df65-qc9gm               2/3       Running   0          51m
kube-system     kube-dns-autoscaler-6c4b786f5-q2s8h     1/1       Running   0          51m
```

- Connection is refused on a host

```C
# curl -k -H "Host: rancher.thetradinghall.com" https://83.166.144.85
curl: (7) Failed to connect to 83.166.144.85 port 443: Connection refused
```

See if something is listening on this port:

Run on the host `netstat -tnlp | grep :443`. If no output, nothing is listening.


Verify if a node answer:

```C
curl -k -H "Host: rancher.thetradinghall.com" https://83.166.144.84
```


**kubectl** is the main command. Find all options in this [cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

- Inspect the deployement:

```C
# kubectl get deployments
NAME      DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
nginx     1         1         1            1           1h
```
Informations given by the above command:

**NAME** lists the names of the Deployments in the cluster.

**DESIRED** displays the desired number of replicas of the application, which you define when you create the Deployment. This is the desired state.

**CURRENT** displays how many replicas are currently running.

**UP-TO-DATE** displays the number of replicas that have been updated to achieve the desired state.

**AVAILABLE** displays how many replicas of the application are available to your users.

**AGE** displays the amount of time that the application has been running.

- Complete view of the cluster:

```C
# kubectl get pods -o wide --all-namespaces
```

- See Nginx listening:

```C
# kubectl get svc
NAME          TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
kubernetes    ClusterIP   10.43.0.1      <none>        443/TCP        14h
mywebserver   NodePort    10.43.151.84   <none>        80:30877/TCP   13
```

- Check No services [and thus no pods] are running in the default K8s space except for the kubernetes API service:

```C
# kubectl get svc
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.43.0.1    <none>        443/TCP   4d
# kubectl get pods
No resources found.
```

_**NOTE**_: adding **-n** to _kubectl_ allow to specify the namespace. Thus, to get logs, one can run this:

```
# kubectl -n <NAMSPACE> logs <NAME>
```

- Get more information in *json* format

```C
# kubectl get -o json pod nginx-68688cc77f-rx7kb
```

- List all resources with different types

```C
# kubectl get all
NAME           DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
deploy/nginx   1         1         0            1           30m

NAME                  DESIRED   CURRENT   READY     AGE
rs/nginx-68688cc77f   1         1         1         30m

NAME           DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
deploy/nginx   1         1         0            1           30m

NAME                  DESIRED   CURRENT   READY     AGE
rs/nginx-68688cc77f   1         1         1         30m

NAME                        READY     STATUS    RESTARTS   AGE
po/nginx-68688cc77f-rx7kb   1/1       Running   0          30m

NAME             TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
svc/kubernetes   ClusterIP   10.43.0.1       <none>        443/TCP        1d
svc/nginx        NodePort    10.43.101.138   <none>        80:32527/TCP   30m
```

- general information about kubelet. The kubelet works in terms of a PodSpec. A PodSpec is a YAML or JSON object that describes a pod.

```C
# docker inspect kubelet 
```

```C
kubectl --kubeconfig etc/kube_config_rancher-cluster.yml get nodes 
NAME             STATUS    ROLES          AGE       VERSION
83.166.144.85    Ready     etcd           1h        v1.10.1
83.166.150.230   Ready     worker         1h        v1.10.1
83.166.154.37    Ready     controlplane   1h        v1.10.1
```



### log into pod

- first list your pods by namespace:

```C
# kubectl -n <namespace> get pod .....
```

- log into the pod:

```C
kubectl -n <namespace> exec -it <pod name> -- /bin/bash
```

**TIP** : If a Pod has more than one Container, use *--container* or -c to specify a Container in the ```kubectl exec``` command.

You may find more completed information on deployements [on kubernetes website](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#use-case) and in the [Kubectl cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)



## Resources

- [Red Hat container orchestration with Kubernetes](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux_atomic_host/7/html/getting_started_with_kubernetes/get_started_orchestrating_containers_with_kubernetes#understanding_kubernetes)
- [Container technology wiki](https://www.aquasec.com/wiki)
- [Nginx Ingress controller](https://github.com/kubernetes/ingress-nginx/blob/master/README.md)
- [HAProxy](http://www.haproxy.org/)
- [Creating a Custom Cluster from Scratch](https://kubernetes.io/docs/getting-started-guides/scratch/)
- [Introduction to kubernetes](https://www.digitalocean.com/community/tutorials/an-introduction-to-kubernetes)
- [Building High-Availability Clusters](https://kubernetes.io/docs/admin/high-availability/building/)
- [Deploy Nginx on a K8s cluster](https://linode.com/docs/applications/containers/how-to-deploy-nginx-on-a-kubernetes-cluster/)
- [Kubernetes clusters for the hobbyist](https://github.com/hobby-kube/guide#security)
- [Most common errors](https://kukulinski.com/10-most-common-reasons-kubernetes-deployments-fail-part-2/)
- [Digital ocean closer look at kubernetes](https://www.digitalocean.com/community/tutorials/webinar-series-a-closer-look-at-kubernetes)
- [Digital ocean getting start with kubernetes](https://www.digitalocean.com/community/tutorials/webinar-series-getting-started-with-kubernetes)
- [running 3 etcd nodes](https://coreos.com/etcd/docs/latest/v2/docker_guide.html)
- [Run HA cluster on Core OS](https://github.com/willrstern/production-docker-ha-architecture)
- [Install rancher load balancer](https://octoperf.com/blog/2016/11/24/rancher-ha/#installing-the-rancher-load-balancer)
- [ssl certificate authority](https://deliciousbrains.com/ssl-certificate-authority-for-local-https-development/)
- [cert manager](https://www.idealcoders.com/posts/rancher/2018/06/rancher-2-x-and-lets-encrypt-with-cert-manager-and-nginx-ingress/)

