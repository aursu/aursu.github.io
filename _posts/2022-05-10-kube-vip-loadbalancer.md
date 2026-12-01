---
layout: post
title: "Kube-Vip Load Balancer for On-Premise Kubernetes"
date: 2022-05-10 10:35:00 +0200
last_modified_at: 2026-12-01
categories: kubernetes networking
description: >-
  Services of type LoadBalancer on bare metal with kube-vip as a DaemonSet:
  the cloud provider for addresses, ARP or BGP to announce them, and a quick
  test.
---

> **Update, December 2026.** Commands and manifests are for kube-vip
> **v1.3.2**; the post was first written for v0.4.4. The documentation moved
> to [kube-vip.io/docs](https://kube-vip.io/docs/), and a Service now asks for
> its address with the `kube-vip.io/loadbalancerIPs` annotation, because
> `spec.loadBalancerIP` is deprecated since Kubernetes 1.24.
>
> The BGP example gives each node its own router ID, the ARP example elects a
> leader per Service, and the RBAC settings and the cloud provider are pinned
> to a version.

[kube-vip](https://kube-vip.io) is an open-source project that provides load
balancing for Kubernetes clusters.

In the cloud, Services are exposed through load balancers that the cloud
provider runs. On bare metal, at the edge or in virtualised environments there
is no such load balancer. kube-vip lets you create `LoadBalancer` Services
there too, with the same experience as in the cloud.

## Installation

The [installation guide](https://kube-vip.io/docs/installation/) offers two
ways to run kube-vip:

1. As [static Pods](https://kube-vip.io/docs/installation/static/), mainly for
   `kubeadm`, because of the order in which `kubeadm` brings the control plane
   up.
2. As a [DaemonSet](https://kube-vip.io/docs/installation/daemonset/), applied
   once the first node is up.

This post uses the DaemonSet. Its behaviour depends on the flags used to
generate the manifest ([all flags](https://kube-vip.io/docs/installation/flags/)):

- `--controlplane` provides and announces a virtual IP for the control plane
  (given with `--address`).
- `--services` load-balances Services: kube-vip watches Services of type
  `LoadBalancer` and, once an address is assigned (by a cloud controller,
  optionally the kube-vip one), announces it over ARP or BGP.
- `--inCluster` makes kube-vip use the `kube-vip` ServiceAccount; a DaemonSet
  needs it.
- `--leaderElection` enables
  [Kubernetes leader election](https://kubernetes.io/blog/2016/01/simple-leader-election-with-kubernetes/)
  for ARP: only the leader may send
  [gratuitous ARP](https://wiki.wireshark.org/Gratuitous_ARP) for an address.
- `--servicesElection` holds that election per Service instead of once for
  all of them (see [ARP](#arp)).

### The kube-vip command

The kube-vip image generates its own manifests, so the RBAC settings and the
DaemonSet below come from the same version. Choose it from the
[releases](https://github.com/kube-vip/kube-vip/releases):

```sh
export KVVERSION=v1.3.2
```

or take the latest one (needs `curl` and `jq`):

```sh
KVVERSION=$(curl -sL https://api.github.com/repos/kube-vip/kube-vip/releases/latest | jq -r ".tag_name")
```

Then make `kube-vip` a command that runs the image. With containerd:

```sh
ctr image pull ghcr.io/kube-vip/kube-vip:$KVVERSION
alias kube-vip="ctr run --rm --net-host ghcr.io/kube-vip/kube-vip:$KVVERSION vip /kube-vip"
```

With Docker (pull the image first, so that the pull messages do not end up in
the generated manifests):

```sh
docker pull ghcr.io/kube-vip/kube-vip:$KVVERSION
alias kube-vip="docker run --rm --network host ghcr.io/kube-vip/kube-vip:$KVVERSION"
```

On a CRI-O node there is no such one-off command; see [On CRI-O](#on-cri-o).

### Install the kube-vip cloud provider

The [kube-vip cloud provider](https://kube-vip.io/docs/usage/cloud-provider/)
assigns addresses to `LoadBalancer` Services from a pool, like a public cloud's
controller does. Its manifest is versioned separately from kube-vip; this post
uses its latest release, [v0.0.13](https://github.com/kube-vip/kube-vip-cloud-provider/releases):

```sh
kubectl apply -f https://raw.githubusercontent.com/kube-vip/kube-vip-cloud-provider/v0.0.13/manifest/kube-vip-cloud-controller.yaml
```

### Create the RBAC settings

As a DaemonSet kube-vip runs as a regular workload and needs access to watch
Services and other objects: a ServiceAccount, a ClusterRole and a
ClusterRoleBinding. Generate them with the same version as the DaemonSet:

```sh
kube-vip manifest rbac | kubectl apply -f -
```

### Create a global address range

The cloud provider takes addresses from the `kubevip` ConfigMap in
`kube-system`:

```sh
kubectl create configmap -n kube-system kubevip \
  --from-literal range-global=192.168.0.33-192.168.0.62
```

### Enable strict ARP in kube-proxy

If kube-proxy runs in IPVS mode, enable strict ARP so that nodes do not answer
ARP requests for addresses they do not own (see
[MetalLB's explanation](https://metallb.io/installation/#preparation)).
kube-proxy reads its configuration when it starts, so restart it after the
change:

```sh
kubectl get configmap kube-proxy -n kube-system -o yaml | \
  sed -e "s/strictARP: false/strictARP: true/" | \
  kubectl apply -f - -n kube-system
kubectl rollout restart daemonset/kube-proxy -n kube-system
```

## Generate the manifest

### ARP

kube-vip can send a gratuitous ARP so that every host on the network learns at
once that the address moved to another MAC. The elected instance binds the
address to an interface of its node and answers for it.

With `--leaderElection` alone, one instance wins one election (the
`plndr-svcs-lock` lease) and holds the addresses of all `LoadBalancer`
Services on its node. `--servicesElection` holds an election per Service, so
the addresses spread over the nodes. It is also what a Service with
`externalTrafficPolicy: Local` needs: then only nodes that run a Pod of that
Service stand for its election, while a single leader without one would get
the traffic and drop it.

kube-vip binds the address to the interface of the default route. If the
address range lives on another interface or VLAN, name it with `--interface`
(or `--serviceInterface` for Services only), or the ARP announcements go out
on the wrong one.

```sh
kube-vip manifest daemonset \
    --inCluster \
    --services \
    --arp \
    --leaderElection \
    --servicesElection
```

The output for v1.3.2:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  labels:
    app.kubernetes.io/name: kube-vip-ds
    app.kubernetes.io/version: v1.3.2
  name: kube-vip-ds
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: kube-vip-ds
  template:
    metadata:
      labels:
        app.kubernetes.io/name: kube-vip-ds
        app.kubernetes.io/version: v1.3.2
    spec:
      containers:
      - args:
        - manager
        env:
        - name: vip_arp
          value: "true"
        - name: port
          value: "6443"
        - name: vip_nodename
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        - name: dns_mode
          value: first
        - name: dhcp_mode
          value: ipv4
        - name: svc_enable
          value: "true"
        - name: svc_leasename
          value: plndr-svcs-lock
        - name: svc_election
          value: "true"
        - name: vip_leaderelection
          value: "true"
        - name: vip_leasename
          value: plndr-cp-lock
        - name: vip_leaseduration
          value: "15"
        - name: vip_renewdeadline
          value: "10"
        - name: vip_retryperiod
          value: "2"
        - name: vip_address
        - name: prometheus_server
          value: :2112
        image: ghcr.io/kube-vip/kube-vip:v1.3.2
        imagePullPolicy: IfNotPresent
        name: kube-vip
        resources: {}
        securityContext:
          capabilities:
            add:
            - NET_ADMIN
            - NET_RAW
            drop:
            - ALL
      hostNetwork: true
      serviceAccountName: kube-vip
  updateStrategy: {}
```

### BGP

With BGP every node announces the addresses. The address is bound to `lo`, so
that no public interface carries a duplicate address. Peers are a
comma-separated list of `address:AS:password:multihop`.

Each node also needs its own BGP router ID. A DaemonSet runs one manifest on
every node, so `--bgpRouterID` would give all of them the same ID. The peers
then see several BGP speakers with one identifier; routers handle that
differently, from refusing sessions to keeping the routes of one speaker
only, which defeats spreading the traffic over the nodes. Leave it out when
generating:

```sh
kube-vip manifest daemonset \
    --interface lo \
    --inCluster \
    --services \
    --bgp \
    --bgppeers 192.168.0.10:65000::false,192.168.0.11:65000::false,192.168.0.12:65000::false
```

and give `bgp_routerid` each node's own address from the
[Downward API](https://kubernetes.io/docs/concepts/workloads/pods/downward-api/)
instead. The generator writes `bgp_routerid` without a value; this is the
output for v1.3.2 with that entry changed by hand:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  labels:
    app.kubernetes.io/name: kube-vip-ds
    app.kubernetes.io/version: v1.3.2
  name: kube-vip-ds
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: kube-vip-ds
  template:
    metadata:
      labels:
        app.kubernetes.io/name: kube-vip-ds
        app.kubernetes.io/version: v1.3.2
    spec:
      containers:
      - args:
        - manager
        env:
        - name: vip_arp
          value: "false"
        - name: port
          value: "6443"
        - name: vip_nodename
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        - name: vip_interface
          value: lo
        - name: dns_mode
          value: first
        - name: dhcp_mode
          value: ipv4
        - name: svc_enable
          value: "true"
        - name: svc_leasename
          value: plndr-svcs-lock
        - name: bgp_enable
          value: "true"
        - name: bgp_routerid
          valueFrom:
            fieldRef:
              fieldPath: status.hostIP
        - name: bgp_as
          value: "65000"
        - name: bgp_peeraddress
        - name: bgp_peerpass
        - name: bgp_peeras
          value: "65000"
        - name: bgp_hold_time
          value: "30"
        - name: bgp_keepalive_interval
          value: "10"
        - name: bgp_peers
          value: 192.168.0.10:65000::false,192.168.0.11:65000::false,192.168.0.12:65000::false
        - name: vip_address
        - name: prometheus_server
          value: :2112
        image: ghcr.io/kube-vip/kube-vip:v1.3.2
        imagePullPolicy: IfNotPresent
        name: kube-vip
        resources: {}
        securityContext:
          capabilities:
            add:
            - NET_ADMIN
            - NET_RAW
            drop:
            - ALL
      hostNetwork: true
      serviceAccountName: kube-vip
  updateStrategy: {}
```

`status.hostIP` is the node's primary address; the router ID must be an IPv4
address, so on a node whose primary address is IPv6 use the environment
variable `bgp_routerinterface` instead (for example `eth0`): kube-vip then
takes the router ID from that interface's address.

Save the output to a file and apply it:

```sh
kubectl apply -f kube-vip-ds.yaml
```

### On CRI-O

`crictl` works with Pods, so `crictl run` is awkward for a one-off command.
Run the generator as a Pod in the cluster instead and read its output; this
works from any machine with `kubectl`:

```sh
kubectl run kube-vip-manifest --restart=Never \
  --image=ghcr.io/kube-vip/kube-vip:v1.3.2 --command -- \
  /kube-vip manifest daemonset --inCluster --services --arp --leaderElection --servicesElection
kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/kube-vip-manifest --timeout=120s
kubectl logs pod/kube-vip-manifest > kube-vip-ds.yaml
kubectl delete pod kube-vip-manifest
```

The `--timeout` leaves time for the first pull of the image; `kubectl wait`
gives up after 30 seconds by default. The RBAC settings come the same way
with `/kube-vip manifest rbac`, and for BGP pass the BGP flags from the
section above instead (and add the router ID as shown there).

## Test it

Deploy the [Hello EKS Anywhere](https://anywhere.eks.amazonaws.com/docs/tasks/workload/test-app/)
test application:

```sh
kubectl apply -f https://anywhere.eks.amazonaws.com/manifests/hello-eks-a.yaml
```

The manifest has its own Service named `hello-eks-a`; add a second one of
type `LoadBalancer`. The annotation asks for a fixed address; without it the
cloud provider picks one from the range:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-eks-a-lb
  annotations:
    kube-vip.io/loadbalancerIPs: "192.168.0.50"
spec:
  type: LoadBalancer
  selector:
    app: hello-eks-a
  ports:
    - port: 80
```

Check that the address answers:

```sh
kubectl get service hello-eks-a-lb
curl http://192.168.0.50
```
