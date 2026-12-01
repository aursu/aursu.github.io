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

### Install the kube-vip cloud provider

The [kube-vip cloud provider](https://kube-vip.io/docs/usage/cloud-provider/)
assigns addresses to `LoadBalancer` Services from a pool, like a public cloud's
controller does:

```sh
kubectl apply -f https://raw.githubusercontent.com/kube-vip/kube-vip-cloud-provider/main/manifest/kube-vip-cloud-controller.yaml
```

### Create the RBAC settings

As a DaemonSet kube-vip runs as a regular workload and needs access to watch
Services and other objects: a ServiceAccount, a ClusterRole and a
ClusterRoleBinding.

```sh
kubectl apply -f https://kube-vip.io/manifests/rbac.yaml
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
[MetalLB's explanation](https://metallb.io/installation/#preparation)):

```sh
kubectl get configmap kube-proxy -n kube-system -o yaml | \
  sed -e "s/strictARP: false/strictARP: true/" | \
  kubectl apply -f - -n kube-system
```

## Generate the manifest

The kube-vip image generates its own DaemonSet manifest. Choose the version
from the [releases](https://github.com/kube-vip/kube-vip/releases):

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

With Docker:

```sh
alias kube-vip="docker run --rm --network host ghcr.io/kube-vip/kube-vip:$KVVERSION"
```

### ARP

kube-vip can send a gratuitous ARP so that every host on the network learns at
once that the address moved to another MAC. With leader election, the elected
instance binds the address to its default interface; Services of type
`LoadBalancer` work the same way.

```sh
kube-vip manifest daemonset \
    --inCluster \
    --services \
    --arp \
    --leaderElection
```

The output for v1.3.2:

```yaml
Unable to find image 'ghcr.io/kube-vip/kube-vip:v1.3.2' locally
v1.3.2: Pulling from kube-vip/kube-vip
67d6dd538c7c: Pulling fs layer
21ce81c7c3c0: Pulling fs layer
44136fa355b3: Already exists
21ce81c7c3c0: Download complete
ce95436d5dfb: Download complete
21ce81c7c3c0: Pull complete
67d6dd538c7c: Download complete
67d6dd538c7c: Pull complete
Digest: sha256:50b25c001fe19628a932b42ec6f8ec31bb65a5e1811a723a57ceddbc5cd5aade
Status: Downloaded newer image for ghcr.io/kube-vip/kube-vip:v1.3.2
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
comma-separated list of `address:AS:password:multihop`; the router ID is
required.

```sh
kube-vip manifest daemonset \
    --interface lo \
    --inCluster \
    --services \
    --bgp \
    --bgpRouterID 192.168.0.1 \
    --bgppeers 192.168.0.10:65000::false,192.168.0.11:65000::false,192.168.0.12:65000::false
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
          value: 192.168.0.1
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

Save the output to a file and apply it:

```sh
kubectl apply -f kube-vip-ds.yaml
```

### On CRI-O

`crictl` works with Pods, so `crictl run` is awkward for a one-off command.
Run the generator as a Pod in the cluster instead and read its output:

```sh
kubectl run kube-vip-manifest --restart=Never \
  --image=ghcr.io/kube-vip/kube-vip:v1.3.2 --command -- \
  /kube-vip manifest daemonset --inCluster --services --arp --leaderElection
kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/kube-vip-manifest
kubectl logs pod/kube-vip-manifest > kube-vip-ds.yaml
kubectl delete pod kube-vip-manifest
```

For BGP, pass the BGP flags from the section above instead.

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
