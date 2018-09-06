# Rancher at work
<!-- TOC -->

- [Rancher at work](#rancher-at-work)
    - [Nginx workload](#nginx-workload)
        - [Deploy workload](#deploy-workload)
        - [Volumes](#volumes)
        - [Load Balancing](#load-balancing)
        - [Test URL](#test-url)
    - [Nginx](#nginx)
        - [Hardening SSL Configuration](#hardening-ssl-configuration)
        - [image](#image)
        - [Container directories](#container-directories)
    - [Certificates](#certificates)
        - [Let's encrypt](#lets-encrypt)
        - [Certmanager](#certmanager)
            - [Prerequisites](#prerequisites)
            - [Installation](#installation)
            - [Configure ClusterIssuers](#configure-clusterissuers)
                - [Letsencrypt CA cluster issuer-staging](#letsencrypt-ca-cluster-issuer-staging)
                - [Certificate-staging](#certificate-staging)
                - [Delete certificate](#delete-certificate)
                - [Letsencrypt CA cluster issuer-production](#letsencrypt-ca-cluster-issuer-production)
                - [Certificate-production](#certificate-production)
            - [Add certificate to Ingress](#add-certificate-to-ingress)
            - [Ingress-shim](#ingress-shim)
                - [How it works](#how-it-works)
    - [Volumes and storages](#volumes-and-storages)
        - [Bind Mount](#bind-mount)
    - [Services](#services)
        - [Add service](#add-service)
    - [Load balancer](#load-balancer)
    - [Resources](#resources)

<!-- /TOC -->

----------------------------
_**NOTE**_: for all the document, we will use the `kube-tth` command which is an alias of _command + configuration file path_: `kube-tth='kubectl --kubeconfig /developement/TTH/rancher/kubeconfig/config-tth'`

-----------------------------

## Nginx workload

We will describe here how to install and configure a `Nginx` workload

### Deploy workload

Cluster `tth` > namespace `backend`. Click on `Deploy`.

Docker image: `nginx:latest`. NO `Port Mapping` as we will add a Load Balacing.We named our workload `tthnginx`


### Volumes

The two directories of interest in the newly created container are `usr/share/nginx` and `/etc/nginx`. We will thus need access to these directories. To achieve this, we will use `Bind-Mount` volumes. We will bind the following directories:

- `/var/srv/html`:`/usr/share/nginx/html`  for Nginx pages

- `/var/srv/nginx`:`/etc/nginx` for Nginx conf

### Load Balancing

We use Ingress controllers. In the `Load Balancing` menu, click `Add Ingress`. Give a name and choose namespace. Then in `Rules` menu, choose `Specifiy a hostname to use` and give `thetradinghall.com`. In `Target`, choose our workload `tthnginx` and port `80`.

![Ingress](Ingress.png)

### Test URL

At this stage, the HTTP service on port 80 shall work. Open the URL [thetradinghall.com](http://thetradinghall.com)

## Nginx

### Hardening SSL Configuration

_**NOTE**_: following our principle to let `/etc/nginx/nginx.conf` with minimum common to all servers, we have created a `/etc/nginx/conf.d/00-ssl.conf` with all parameters needed for HTTPS.

```C
/etc/nginx/conf.d/00-ssl.conf
---------------------------------------
server_tokens off;
ssl_session_timeout 4h;
ssl_session_cache shared:SSL:10m;
ssl_prefer_server_ciphers on;
ssl_dhparam /etc/pki/tls/certs/dhparam.pem;
ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
add_header Strict-Transport-Security "max-age=63072000; includeSubdomains; preload";
add_header X-Frame-Options SAMEORIGIN;
add_header X-Content-Type-Options nosniff;
ssl_session_tickets on;

ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';
ssl_stapling on;
ssl_stapling_verify on;
resolver 8.8.8.8 8.8.4.4 valid=300s;
```

------------------

For more details about Nginx configuration, as its optimisation, please visit the [Tradinghall Nginx wiki](https://github.com/gabx/thetradinghall/wiki/Nginx)

### image

For convenience, in the `projects/Namespaces` menu , We define a new project named _website_. This project will hold everything our website related (http, UI, etc). In this project, let's create a `frontend` and `backend` namespaces.

In the **backend** namespace, we deploy the **nginx** workload by clicking on the `deploy` button. To view container content, we must find the container running nginx image and log into.

```C
# docker ps | grep nginx
6:661782da42e6        docker.io/nginx@sha256:a65beb8c90a08b22a9ff6a219c2f363e16c477b6d610da28fe9cba37c2c3a2ac                                             "nginx -g 'daemon ..."   2 days ago          Up 2 days  
# docker container exec -ti 661782da42e6 /bin/bash
```

### Container directories






## Certificates

### Let's encrypt

https://store.docker.com/community/images/garymonson/lets-encrypt-nginx

### Certmanager

![certmanager](certmanager.png)

[Certmanager](https://github.com/jetstack/cert-manager) is a Kubernetes addon to automate the management and issuance of TLS certificates from various issuing sources.
It can be installed from the Helm catalog on the Rancher UI. To get this setup in a kubernetes cluster, there are 3 main moving pieces:

- the cert-manager service which ensures TLS certs are valid, up to date, and renew them when needed.
- the clusterIssuer resource which defines what Certificate Authority to use
- the certificate resource which defines the certificate that should be created

Here is how Cert-manager works:

- you create an Issuer config which tels the Cert-Manager how to use the ACME API (you will usualy have only 2, staging and prod)
- you create a Certificate definition telling which domains need SSL
- Cert-Manager request the certificates for you


In order to begin issuing certificates we need to [set up a ClusterIssuer or Issuer resource](http://cert-manager.readthedocs.io/en/latest/getting-started/3-configuring-first-issuer.html).

_**NOTE**_: [ClusterIssuers](https://cert-manager.readthedocs.io/en/latest/reference/clusterissuers.html) are a resource type similar to Issuers. They are specified in exactly the same way, but they do not belong to a single namespace and can be referenced by Certificate resources from multiple different namespaces. We will choose this Issuer.

Here is how it works:

- you create an Issuer config which tells the Cert-Manager how to use the ACME API (you will usually have only 2, staging and prod)
- you create a Certificate definition telling which domains need SSL
- Cert-Manager request the certificates for you

#### Prerequisites

1- make sure you have properly configured and deployed `nginx-ingress`. To ensure, run the following:

```C
#  kube-tth  get pods -n ingress-nginx   
NAME                                    READY     STATUS    RESTARTS   AGE
default-http-backend-564b9b6c5b-sltc8   1/1       Running   0          6d
nginx-ingress-controller-bm8kw          1/1       Running   0          6d

```

2- make sure we have at least one service available publicly. This is the case for `thetradinghall`.

#### Installation

In `Global` menu > `Catalogs`, enable `Helm Stable`. Then, in `tth` cluster `website` project, open the `Catalog Apps` menu on the top bar and click `Launch`. It opens the list of available apps from our catalogs.

![catalog](catalog-certmanager.png)

#### Configure ClusterIssuers

These represent a certificate authority from which signed x509 certificates can be obtained, such as _Let’s Encrypt_, or your own signing key pair stored in a Kubernetes Secret resource.

`cert-manager` can be used to obtain certificates from a CA using the [ACME](https://en.wikipedia.org/wiki/Automated_Certificate_Management_Environment) protocol. The ACME protocol supports various challenge mechanisms which are used to prove ownership of a domain so that a valid certificate can be issued for that domain.

One such challenge mechanism is the HTTP-01 challenge. With a HTTP-01 challenge, you prove ownership of a domain by ensuring that a particular file is present at the domain. There is too the DNS-01 challenge.

_**NOTE**_: we first use the letsencrypt staging ACME server just for testing, once this worked, we will switch over to letsencrypt production server.

This is a two step affair: first we do staging (see if it works), then we do production

##### Letsencrypt CA cluster issuer-staging

Write the following `letsencrypt-clusterissuer-staging.yaml` file:

```C
apiVersion: certmanager.k8s.io/v1alpha1
kind: ClusterIssuer
metadata:
  name: letsencrypt-cluster-staging
spec:
  acme:
    # The ACME server URL
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    # Email address used for ACME registration
    email: arnaud.gaboury@gmail.com
    # Name of a secret used to store the ACME account private key
    privateKeySecretRef:
      name: letsencrypt-cluster-staging
    # Enable the HTTP-01 challenge provider
    http01: {}
```

then run from the same directory:
```C
% kube-tth create -f letsencryp-clusterissuer-staging.yaml  
clusterissuer "letsencrypt-cluster-staging" created
```

Verify:

```C
% kube-tth describe clusterissuer letsencrypt-cluster-staging
Name:         letsencrypt-cluster-staging
Namespace:    
Labels:       <none>
Annotations:  <none>
API Version:  certmanager.k8s.io/v1alpha1
Kind:         ClusterIssuer
Metadata:
  Cluster Name:        
  Creation Timestamp:  2018-07-15T14:08:27Z
  Generation:          1
  Resource Version:    1022991
  Self Link:           /apis/certmanager.k8s.io/v1alpha1/clusterissuers/letsencrypt-cluster-staging
  UID:                 8b805545-8838-11e8-b5cb-fa163e603fa2
Spec:
  Acme:
    Email:  arnaud.gaboury@gmail.com
    Http 01:
    Private Key Secret Ref:
      Key:   
      Name:  letsencrypt-cluster-staging
    Server:  https://acme-staging-v02.api.letsencrypt.org/directory
Status:
  Acme:
    Uri:  https://acme-staging-v02.api.letsencrypt.org/acme/acct/6460919
  Conditions:
    Last Transition Time:  2018-07-15T14:08:30Z
    Message:               The ACME account was registered with the ACME server <<<
    Reason:                ACMEAccountRegistered
    Status:                True
    Type:                  Ready
Events:                    <none>
```

##### Certificate-staging

`certificate.yaml` file

```C
apiVersion: certmanager.k8s.io/v1alpha1
kind: Certificate
metadata:
  name: thetradinghall-com
  namespace: backend
spec:
  secretName: thetradinghall-com-tls
  issuerRef:
    name: letsencrypt-cluster-staging
    kind: ClusterIssuer
  commonName: www.thetradinghall.com
  dnsNames:
  - thetradinghall.com

  acme:
    config:
    - http01:
        ingressClass: nginx
      domains:
      - www.thetradinghall.com
      - thetradinghall.com
```
---
_**NOTE**_: for the Wildcard Certification (`commonName: '*.thetradinghall.com'`), we can only use dns01 validation methods. Thus the use of hard coded common and DNS names in our certificate.


then run from the same directory:

```C
%  kube-tth create -f certificate.yaml
certificate "thetradinghall-com" created
```

Then verify:

```C
% kube-tth -n default get certificate         
NAME                          AGE
longhorn-thetradinghall-com   27s
--------------------------
% kube-tth -n backend describe certificate thetradinghall-com
-------
Name:         thetradinghall-com
Namespace:    backend
Labels:       <none>
Annotations:  <none>
API Version:  certmanager.k8s.io/v1alpha1
Kind:         Certificate
.....
Events:
Events:
  Type    Reason        Age   From          Message
  ----    ------        ----  ----          -------
  Normal  CreateOrder   33s   cert-manager  Created new ACME order, attempting validation...
  Normal  IssueCert     32s   cert-manager  Issuing certificate...
  Normal  CertObtained  29s   cert-manager  Obtained certificate from ACME server
  Normal  CertIssued    29s   cert-manager  Certificate issued successfully
```

_**NOTE**_: Once our certificate has been obtained, cert-manager will periodically check its validity and attempt to renew it if it gets close to expiry. cert-manager considers certificates to be close to expiry when the ‘Not After’ field on the certificate is less than the current time plus 30 days.

See the certificate on Rancher UI in `Resources` > `Certificates` menu

![TLS certificate](tls-cert.png)


##### Delete certificate

AS we will go production, we delete the staging one:

```C
% kube-tth -n backend delete certificate thetradinghall-com  
```

_**NOTE**_: we need to manually delete it on Rancher UI.

##### Letsencrypt CA cluster issuer-production

Change name from `letsencrypt-cluster-staging` to `letsencrypt-cluster` and remove `staging` from letsencrypt server URL.

##### Certificate-production

In the `certificate.yaml` file, remove `staging` from Issuer name.

Then again run `kube-tth create` with both files.

#### Add certificate to Ingress

In Rancher UI

#### Ingress-shim

`cert-manager` can be configured to automatically provision TLS certificates for Ingress resources via annotations on your Ingresses. A small sub-component of `cert-manager`, `ingress-shim`, is responsible for this.

A small sub-component of cert-manager, `ingress-shim`, is responsible for this.

##### How it works

`ingress-shim` watches Ingress resources across your cluster. If it observes an Ingress with any of the annotations described in the 'Usage' section, it will ensure a Certificate resource with the same name as the Ingress, and configured as described on the Ingress exists.

To use [Ingress-shim](http://docs.cert-manager.io/en/latest/reference/ingress-shim.html), below options have to be entered in `Cert-manager` configuration options:

```
ingressShim.defaultIssuerName: letsencrypt-cluster
ingressShim.defaultIssuerKind: ClusterIssuer
```

Below annotation shall be added to any Ingress which wants to profit from `ingress-shim`. From rancher UI, `Load Balancing` > `Labels & Annotations`

```
kubernetes.io/tls-acme: "true"
```

In the above example, `cert-manager` will create Certificate resources that reference the ClusterIssuer letsencrypt-cluster for all Ingresses that have a `kubernetes.io/tls-acme: "true"` annotation.

You can specify [these annotations](https://github.com/jetstack/cert-manager/blob/master/docs/reference/ingress-shim.rst) on ingresses in order to trigger Certificate resources to be automatically created.

## Volumes and storages

When deploying an application that needs to retain data, you’ll need to create [persistent storage](https://rancher.com/docs/rancher/v2.x/en/concepts/volumes-and-storage/). Persistent storage allows you to store application data external from the pod running your application. 

There are two ways to create persistent storage in Kubernetes: Persistent Volumes (PVs) and Storage Classes.

### Persistent volumes

[Persistent Volumes](https://rancher.com/docs/rancher/v2.x/en/k8s-in-rancher/volumes-and-storage/#persistent-volumes) are pre-provisioned storage volumes that you can bind to pods later. When the application starts, it creates Persistent Volume Claims (**PVC**) that bind to persistent volumes. Each PVC binds to one PV that includes the minimum resources that the PVC requires.

In Rancher UI, choose the cluster, then `Stoareg` > `Persistent volumes` > `Add Volume`.


### Storage class

[Storage Classes](https://rancher.com/docs/rancher/v2.x/en/k8s-in-rancher/volumes-and-storage/#storage-classes) allow you to create PVCs dynamically without having to create PVs first.
When installing Longhorn, a `longhorn storage class` has been created.

You can mount Persistent Volumes following workload creation using `Persistent Volume Claim`.

### Persistent volumec laim


### Longhorn

#### Installation

Use Helm catalog to install Longhorn.

#### Certification

Use the [certificate](##certificates) section to create a Let's encrypt TLS certificate and associate it with Longhorn Ingress.





https://rancher.com/docs/rancher/v2.x/en/tasks/clusters/adding-storage/


### Bind Mount

Mount point:

If you use selinux you can add the `z` or `Z` options to modify the selinux label of the host file or directory being mounted into the container. This affects the file or directory on the host machine itself and can have consequences outside of the scope of Docker.

- The `z` option indicates that the bind mount content is shared among multiple containers.
- The `Z` option indicates that the bind mount content is private and unshared.

Without the :Z suffix you get permission denied errors when trying to read/write files in the shared host directory. With :Z everything works as expected.
```C
docker create -v /path/to/hostdir:/path/inside/container:Z --name contaìner ...
```

_**NOTE**_ : because of SElinux, if you want to mount `/var/srv` from your node to the container, run the following command for directory and contents:
```C
# chcon -R system_u:object_r:container_file_t:s0 /var/srv
```

When using [SELinux for controlling processes within a container](http://www.projectatomic.io/blog/2015/06/using-volumes-with-docker-can-cause-problems-with-selinux/), you need to make sure any content that gets volume mounted into the container is readable, and potentially writable, depending on the use case.
`chcon -Rt svirt_sandbox_file_t /var/db`




## Services

A workload can be :

- accessed by other workloads in the cluster
- exposed to the outside world

We can achieve these goals by creating a [Service](https://rancher.com/docs/rancher/v2.x/en/concepts/workloads/#services). Rancher UI simplifies this mapping process by automatically creating a service along with the workload, using the service port and type that you select.

**Services are mapped to the underlying workload’s pods using a [selector/label](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/#service-and-replicationcontroller) approach** .

The different types of services are described in the [Kuernetes documentation](https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types). They are:

- Cluster IP: Exposes the service on a cluster-internal IP. Choosing this value makes the service only reachable from within the cluster. This is the default `ServiceType`.

- NodePort: Exposes the service on each Node’s IP at a static port (the `NodePort`). A `ClusterIP service`, to which the `NodePort` service will route, is automatically created. You’ll be able to contact the `NodePort` service, from outside the cluster, by requesting `<NodeIP>:<NodePort>`.

- LoadBalancer: Exposes the service externally using a cloud provider’s load balancer. `NodePort` and `ClusterIP` services, to which the external load balancer will route, are automatically created.

### Add service

First select `Cluster` > `Namespace` to access the wanted `Workload`. On the top menu bar, select `Service Discovery`. This page lists all registered `Records`. Click on `Add Record` and select the kind of DNS you want.

![Add record](add_record.png)

For our website TheTradingHall, we will add `An external hostname` named `thetradinghall.com`. Please note this FQDN has been previously added on our free DNS server [Hurricane Electric](https://dns.he.net/).

![Services](Service.png)

## Load balancer

Only [Layer 7 Load Balancer](https://rancher.com/docs/rancher/v2.x/en/concepts/load-balancing/) are supported with Bare metal VM.

There are mainly two ways to run a LoadBalancer in front of our cluster. One is with an external app such [Traefik](https://docs.traefik.io) or already installed [Nginx Ingress Controller](https://kubernetes.github.io/ingress-nginx/).


exposes the external IP of all nodes that run the Nginx Ingress Controller.

## Resources

- [Ideal coders: Rancher 2, lets encrypt and cert-manager](https://www.idealcoders.com/posts/rancher/2018/06/rancher-2-x-and-lets-encrypt-with-cert-manager-and-nginx-ingress/)
- [TLS with Certmanager](https://itnext.io/automated-tls-with-cert-manager-and-letsencrypt-for-kubernetes-7daaa5e0cae4)
- [Let's encrypt certificates for a Kubernetes cluster](https://github.com/jetstack/cert-manager)
- [Cert-manager Helm chart](https://github.com/kubernetes/charts/tree/master/stable/cert-manager)
- [Use cert-manager to expose dahsboard](https://itnext.io/how-to-expose-your-kubernetes-dashboard-with-cert-manager-422ab1e3bf30)
