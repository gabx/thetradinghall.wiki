# TRAEFIK

<!-- TOC -->

- [TRAEFIK](#traefik)
    - [Microservice architecture](#microservice-architecture)
        - [Reverse proxy server](#reverse-proxy-server)
    - [Load balancer vs HGigh availability](#load-balancer-vs-hgigh-availability)
        - [Load balancer](#load-balancer)
        - [HAProxy](#haproxy)
            - [Configuring HAProxy Global Settings](#configuring-haproxy-global-settings)
            - [Enabling SSL in HAProxy](#enabling-ssl-in-haproxy)
            - [Open HAProxy Ports on Firewall](#open-haproxy-ports-on-firewall)
    - [Resources](#resources)

<!-- /TOC -->
[Traefik](https://traefik.io/) is a modern HTTP reverse proxy and load balancer made to deploy microservices with ease. It supports several backends with [Rancher](https://rancher.com) among many others, to manage its configuration automatically and dynamically.

Træfik has a simple Web UI based on AngularJS.

## Microservice architecture

Traditional reverse-proxies require that you configure each route that will connect paths and subdomains to each microservice. In an environment where you add, remove, kill, upgrade, or scale your services many times a day, the task of keeping the routes up to date becomes tedious.

Træfik listens to your service registry/orchestrator API and instantly generates the routes so your microservices are connected to the outside world -- without further intervention from your part.

### Reverse proxy server

Implementing a reverse proxy server gives you architectural flexibility. A reverse proxy server,static and application file caching, and SSL/TLS and HTTP/2 termination all take load off your application, freeing it to “do what only it” – the application – “can do”.

## Load balancer vs HGigh availability

Clustering, in the context of computing, is using a bunch of computers (often called nodes) to split the work/data that would otherwise not be reasonably done on a single computer.

Load balancing is simply a smart gateway that assigns clients to various servers so that they all have more or less equal usage. In that case, each server is operating independently and running an identical application(s).


### Load balancer

### HAProxy

HAProxy stands for High Availability proxy. It is a Free and open source application written in C programming Language. HAProxy application is used as TCP/HTTP Load Balancer and for proxy Solutions. The most common use of the HAProxy application is to distribute the workload across multiple servers e.g., web server, database server, etc thus improving the overall performance and reliability of server environment.

#### Configuring HAProxy Global Settings

default variables in ‘/etc/haproxy/haproxy.cfg
we need to define [front-end and back-end](https://www.tecmint.com/install-haproxy-load-balancer-in-linux/2/) as shown below for Balancer in ‘/etc/haproxy/haproxy.cfg

We will configure HAProxy as a transparent proxy, i.e., it will pass on the original user's IP address in a field called X-Forwarded-For to the backend web servers.

#### Enabling SSL in HAProxy

edit the haproxy configuration and add the SSL front-end as below.

#### Open HAProxy Ports on Firewall




## Resources

- [Load balancing with traefik](https://medium.com/@tiangolo/stack-service-load-balancing-with-traefik-in-rancher-docker-12ce15a8e35d)