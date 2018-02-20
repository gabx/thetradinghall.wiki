# Kubernetes

[Kubernetes](https://kubernetes.io/) is an open-source system for automating deployment, scaling,
and management of containerized applications. Kubernetes simplifies and automates the process of deploying containerized applications at scale. Kubernetes provides a _container-centric_ management environment. It orchestrates computing, networking, and storage infrastructure on behalf of user workloads.

The principle of single responsibility is an important design pattern when looking at building scalable applications with Kubernetes.

One of the key pieces of the master (not included in the visual) is **etcd**. It is a lightweight and distributed _key/value_ store that holds configuration data. Each node, or **kubelet**, can access this data in etcd through a HTTP/JSON API interface.


## Containers

The _New Way_ is to deploy containers based on operating-system-level virtualization rather than hardware virtualization. These containers are isolated from each other and from the host: they have their own filesystems, they can’t see each others’ processes, and their computational resource usage can be bounded. They are easier to build than VMs, and because they are decoupled from the underlying infrastructure and from the host filesystem, they are portable across clouds and OS distributions.




## Kubernetes Architecture

At a high-level, a Kubernetes cluster comprises a **_master_** and a **_set of nodes_**.


* the Master coordinates the cluster
* nodes are the workers that run applications

The Master is responsible for managing the cluster. The master coordinates all activities in your cluster, such as scheduling applications, maintaining applications' desired state, scaling applications, and rolling out new updates.

A node is a VM or a physical computer that serves as a worker machine in a Kubernetes cluster. Each node has a _Kubelet_, which is an agent for managing the node and communicating with the Kubernetes master.

* The master is the Kubernetes _control plane_ and has a number of cluster-wide components,
including an API server that tools (e.g. kubectl) use to interact with the cluster.
* Each node has a kubelet service which receives orders from the master and a container
runtime (including but not limited to Docker) which it interfaces to manage container
 instances.

When you deploy applications on Kubernetes, you tell the master to start the application containers. The master schedules the containers to run on the cluster's nodes. The nodes communicate with the master using the Kubernetes API, which the master exposes.


## Terminology

**Pods, replication controllers** and **services** are the fundamental units of Kubernetes
used to describe the desired state of a system.
The controlling services in a Kubernetes cluster are called the master, or control plane, components.
The servers running these components have a number of unique services that are used to manage
the cluster's workload and direct communications across the system. Below, we will cover these components.

### Pods
If you imagine Kubernetes as a Lego® castle, [pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-overview/)
are the smallest block you can pick out.
By themselves, they are the smallest unit you can deploy.  Pods are collections of
Docker containers co-located on the same host.
These containers have shared fate (i.e. they start and stop together) and can share
data using volumes. Typically, a pod may only contain a single container (e.g. a web server),
but other containers may also exist in a pod and share network namespace and volumes;
for example, a separate container may include an application to process HTTP access/error log files and ship elsewhere.

When the pods share the same namespace, all the containers in a pod:

* Share an IP address
* Share port space
* Find each other over localhost
* Communicate over IPC namespace
* Have access to shared volumes

### Replica sets or replica controllers

[Replica sets](https://kubernetes.io/docs/concepts/workloads/controllers/repli)
are where some of the magic begins to happen with automatic scheduling or
rescheduling. Replica sets ensure that a number of pod instances (called replicas) are running at any moment.

The replication controller is delegated responsibility over maintaining a desired number of copies.
This means that if a container temporarily goes down, the replication controller
might start up another container. If the first container comes back online, the controller will kill off one of the container.

### Service
A [service](https://kubernetes.io/docs/concepts/services-networking/service/),
when described this way, is a unit that acts as a basic load balancer and
ambassador for other containers. A service groups together logical collections of
pods that perform the same function to present them as a single entity.



### Master Components
#### API Server

For Kubernetes to be useful, it needs to know what sort of cluster state you want it to maintain.
Your _YAML_ or _JSON_ configuration files declare this desired state in terms of one or more API objects, such as Deployments. To make updates to your cluster’s state, you submit these files to the Kubernetes API server ```kube-apiserver```.

The API server implements a RESTful interface, which means that many different tools and libraries can readily communicate with it. A client called _kubecfg_ is packaged along with the server-side tools and can be used from a local computer to interact with the Kubernetes cluster.

#### Controller Manager Service

Once you’ve declared your desired state through the Kubernetes API, the controllers
work to make the cluster’s current state match this desired state.

All of these controllers implement a control loop. For simplicity, you can think of this as the following:

```
    What is the current state of the cluster (X)?
    What is the desired state of the cluster (Y)?
    X == Y ?
        true - Do nothing.
        false - Perform tasks to get to Y (such as starting or restarting containers, or scaling the number of replicas of a given application).

    (Return to 1)
```


### Etcd
One of the fundamental components that Kubernetes needs to function is a globally
available configuration store. Kubernetes uses **etcd** to store configuration data
that can be used by each of the nodes in the cluster.

The **etcd** project, developed by the [CoreOS team](https://coreos.com/), is a
lightweight, distributed key-value store that can be distributed across multiple nodes.
Labels are a simple but important concept in Kubernetes. Labels are key/value pairs
attached to objects in Kubernetes, like pods.
Kubernetes uses etcd to store configuration data that can be used by each of the nodes in the cluster.









### Deployments
Deployments are a declarative way to deploy and manage software.




## Install

```
# dnf install kubernetes etcd
# dnf install golang libvirt-daemon-kvm
# dnf install qemu-kvm
# dnf install kubernetes libvirt-daemon-kvm kvm nodejs docker  
```


You can also install other cool tools like cockpit-kubernetes (integration with Cockpit)
and kubernetes-ansible (provisioning Kubernetes with Ansible playbooks and roles).

This [Fedora magazine](https://fedoramagazine.org/minikube-kubernetes/) article details how to install _minikube_ package.


## Configure

### Configuration Best Practices
https://kubernetes.io/docs/concepts/configuration/overview/



## Monitoring

### Web UI-Dashboard

[Dashboard](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/) is a web-based Kubernetes user interface. You can use Dashboard to deploy containerized applications to a Kubernetes cluster, troubleshoot your containerized application, and manage the cluster itself along with its attendant resources. You can use Dashboard to get an overview of applications running on your cluster, as well as for creating or modifying individual Kubernetes resources (such as Deployments, Jobs, DaemonSets, etc). For example, you can scale a Deployment, initiate a rolling update, restart a pod or deploy new applications using a deploy wizard.

Dashboard also provides information on the state of Kubernetes resources in your cluster, and on any errors that may have occurred.

### Logging

Application and systems logs can help you understand what is happening inside your cluster. The logs are particularly useful for debugging problems and monitoring cluster activity. Most modern applications have some kind of logging mechanism; as such, most container engines are likewise designed to support some kind of logging. The easiest and most embraced logging method for containerized applications is to write to the standard output and standard error streams.

However, the native functionality provided by a container engine or runtime is usually not enough for a complete logging solution. For example, if a container crashes, a pod is evicted, or a node dies, you’ll usually still want to access your application’s logs. As such, logs should have a separate storage and lifecycle independent of nodes, pods, or containers. This concept is called [cluster-level-logging](https://kubernetes.io/docs/concepts/cluster-administration/logging/). Cluster-level logging requires a separate backend to store, analyze, and query logs. Kubernetes provides no native storage solution for log data, but you can integrate many existing logging solutions into your Kubernetes cluster.















## resources

* [Digital ocean: introduction to kubernetes](https://www.digitalocean.com/community/tutorials/an-introduction-to-kubernetes)
* [blog: getting start with local deployment](https://blog.jetstack.io/blog/k8s-getting-started-part2/)
* [Hello minikube on Feodra 25](https://rockfloat.com/post/kubernetes-hello-minikube-fedora-25.html)
