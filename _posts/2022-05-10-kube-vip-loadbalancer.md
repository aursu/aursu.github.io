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

> **Update, December 2026.** Commands and manifests are now for kube-vip
> **v1.3.2** (the post was first written for v0.4.4). The documentation moved
> to [kube-vip.io/docs](https://kube-vip.io/docs/), and a Service asks for its
> address with the `kube-vip.io/loadbalancerIPs` annotation, because
> `spec.loadBalancerIP` is deprecated since Kubernetes 1.24.

[kube-vip](https://kube-vip.io) is an open-source project that provides load
balancing for Kubernetes clusters.

In the cloud, Services are exposed through load balancers run by the cloud
provider. On bare metal, at the edge or in virtualized environments there is
no such load balancer. kube-vip lets us create `LoadBalancer` Services there
too, with the same experience as in the cloud.

## Installation

The [installation guide](https://kube-vip.io/docs/installation/) offers two
ways to run kube-vip:

1. As [static Pods](https://kube-vip.io/docs/installation/static/), mainly for
   `kubeadm`, because of the order in which `kubeadm` brings the control plane
   up.
2. As a [DaemonSet](https://kube-vip.io/docs/installation/daemonset/), applied
   once the first node is up.

Here we use the DaemonSet. What it does depends on the flags we generate the
manifest with ([all flags](https://kube-vip.io/docs/installation/flags/)):

- `--controlplane` provides and announces a virtual IP for the control plane
  (set with `--address`).
- `--services` load-balances Services: kube-vip watches Services of type
  `LoadBalancer` and announces their address over ARP or BGP once it is
  assigned (by a cloud controller, for example the kube-vip one).
- `--inCluster` makes kube-vip use the `kube-vip` ServiceAccount. A DaemonSet
  needs it.
- `--leaderElection` turns on
  [Kubernetes leader election](https://kubernetes.io/blog/2016/01/simple-leader-election-with-kubernetes/)
  for ARP. Only the leader sends
  [gratuitous ARP](https://wiki.wireshark.org/Gratuitous_ARP) for an address.
- `--servicesElection` runs that election per Service (see [ARP](#arp)).

kube-vip announces the addresses with ARP or with BGP. On a small cluster or a
lab on one flat L2 network, ARP is the simplest choice: nothing changes on the
routers. BGP pays off once the cluster sits behind a router or ToR switch that
speaks BGP (FRR, BIRD or hardware) and the traffic should be spread over
several nodes rather than go through the one node that holds an address.

### The kube-vip command

The kube-vip image generates its own manifests, so the RBAC settings and the
DaemonSet come from the same version. Pick one from the
[releases](https://github.com/kube-vip/kube-vip/releases):

```sh
export KVVERSION=v1.3.2
```

or take the latest one (needs `curl` and `jq`):

```sh
KVVERSION=$(curl -sL https://api.github.com/repos/kube-vip/kube-vip/releases/latest | jq -r ".tag_name")
```

Then we make `kube-vip` a command that runs the image. With containerd:

```sh
ctr image pull ghcr.io/kube-vip/kube-vip:$KVVERSION
alias kube-vip="ctr run --rm --net-host ghcr.io/kube-vip/kube-vip:$KVVERSION vip /kube-vip"
```

With Docker:

```sh
docker pull ghcr.io/kube-vip/kube-vip:$KVVERSION
alias kube-vip="docker run --rm --network host ghcr.io/kube-vip/kube-vip:$KVVERSION"
```

For CRI-O, see [On CRI-O](#on-cri-o) below.

### Install the kube-vip cloud provider

The [kube-vip cloud provider](https://kube-vip.io/docs/usage/cloud-provider/)
assigns addresses to `LoadBalancer` Services from a pool, like a public
cloud's controller does. It has its own releases. At the time of writing the
latest is [v0.0.13](https://github.com/kube-vip/kube-vip-cloud-provider/releases):

```sh
kubectl apply -f https://raw.githubusercontent.com/kube-vip/kube-vip-cloud-provider/v0.0.13/manifest/kube-vip-cloud-controller.yaml
```

### Create the RBAC settings

As a DaemonSet, kube-vip runs as a regular workload and needs access to
Services and other objects: a ServiceAccount, a ClusterRole and a
ClusterRoleBinding. We generate them with the same version as the DaemonSet:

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

If kube-proxy runs in IPVS mode, enable strict ARP so that nodes don't answer
ARP requests for addresses they don't own (see
[MetalLB's explanation](https://metallb.io/installation/#preparation)), then
restart kube-proxy to pick up the change:

```sh
kubectl get configmap kube-proxy -n kube-system -o yaml | \
  sed -e "s/strictARP: false/strictARP: true/" | \
  kubectl apply -f - -n kube-system
kubectl rollout restart daemonset/kube-proxy -n kube-system
```

## Generate the manifest

### ARP

kube-vip can send a gratuitous ARP, so every host on the network learns at
once that the address moved to another MAC.

With `--leaderElection` alone, a single node wins the `plndr-svcs-lock` lease
and owns every `LoadBalancer` address in the cluster. Adding
`--servicesElection` runs a separate election per Service. That spreads the
addresses across the nodes and makes `externalTrafficPolicy: Local` work, as
only nodes running a Pod of the Service can become its leader.

By default kube-vip uses the interface of the default route. If the address
range is on a different NIC or VLAN, pass `--interface` (or
`--serviceInterface` for Services only).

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

With BGP every node announces the addresses. We bind them to `lo`, so that no
public interface carries a duplicate address. Peers are a comma-separated list
of `address:AS:password:multihop`.

Don't pass a fixed `--bgpRouterID` to a DaemonSet: every node would announce
itself with the same router ID, which breaks peering or traffic distribution
across the nodes, depending on the router. Generate the manifest
without it:

```sh
kube-vip manifest daemonset \
    --interface lo \
    --inCluster \
    --services \
    --bgp \
    --bgppeers 192.168.0.10:65000::false,192.168.0.11:65000::false,192.168.0.12:65000::false
```

The result is the ARP manifest above with BGP settings instead of the ARP and
election ones. The generator leaves `bgp_routerid` empty, and we fill it with
each node's own address through the
[Downward API](https://kubernetes.io/docs/concepts/workloads/pods/downward-api/).
The BGP part of `env` for v1.3.2, with that one change:

```yaml
env:
- name: vip_arp
  value: "false"
- name: vip_interface
  value: lo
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
```

The router ID has to be an IPv4 address. If a node's primary address is IPv6,
set the environment variable `bgp_routerinterface` instead (for example to
`eth0`), and kube-vip takes the router ID from that interface.

Save the manifest to a file and apply it:

```sh
kubectl apply -f kube-vip-ds.yaml
```

### On CRI-O

`crictl` works with Pods, which makes it awkward for a one-off command. We can
run the generator as a Pod in the cluster instead and read its output. This
works from any machine with `kubectl`, not only on CRI-O nodes:

```sh
kubectl run kube-vip-manifest --restart=Never \
  --image=ghcr.io/kube-vip/kube-vip:v1.3.2 --command -- \
  /kube-vip manifest daemonset --inCluster --services --arp --leaderElection --servicesElection
kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/kube-vip-manifest --timeout=120s
kubectl logs pod/kube-vip-manifest > kube-vip-ds.yaml
kubectl delete pod kube-vip-manifest
```

Use `/kube-vip manifest rbac` or the BGP flags above as the command for the
other manifests.

## Test it

Deploy the [Hello EKS Anywhere](https://anywhere.eks.amazonaws.com/docs/tasks/workload/test-app/)
test application:

```sh
kubectl apply -f https://anywhere.eks.amazonaws.com/manifests/hello-eks-a.yaml
```

The manifest has its own Service named `hello-eks-a`. We add a second one of
type `LoadBalancer`. The annotation asks for a fixed address. Without it the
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

If `curl` hangs even though the Service has its `EXTERNAL-IP`, check the kube-vip
logs and, from another host on the subnet, whether the address resolves over
ARP:

```sh
kubectl -n kube-system logs -l app.kubernetes.io/name=kube-vip-ds
arping -c 3 192.168.0.50
ip neigh show 192.168.0.50
```

The usual causes are a kube-proxy that was not restarted after enabling strict
ARP, and kube-vip announcing on the wrong interface.
