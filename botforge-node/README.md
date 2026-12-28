# botforge-node

A machine that joins a Kubernetes cluster as a node and runs builds and tests as jobs, with
`/dev/kvm` for those that start VMs. The cluster is one that is there already: this image makes none.

**For your own code only,** unless the cluster also refuses what a job's pod may not ask for: host paths,
privileges, tokens. That comes with what makes the jobs, and isn't here. Here are the
[fence](#the-fence) round the jobs, and the [walls](#the-walls) round the machine's own login.

## What it needs

- A cluster made by `kubeadm`, of the Kubernetes minor version in
  [`files/versions.env`](files/versions.env). `kubeadm join` works within one minor version.
- `/dev/kvm`: a bare server, or a VM with nested virtualisation.
- IPv4. Jobs get no IPv6.
- Nothing that puts its own pods on every node and tolerates any taint, unless it can leave this one out:
  this machine has no network plugin of the cluster's and no `kube-proxy`. `cluster/node apart`, below, says
  which do, and changes them.

It is built as the other images here, on top of `botwork-base`:

```bash
. .botforge.env
botforge build botwork-base
botforge build botforge-node
```

## The walls

The machine runs code that nobody may have read, so it is taken for lost: root there has the kubelet's
login. [`cluster/node`](cluster/node), run where `kubectl` has an admin's login, holds that login down:

- **It writes about itself and its jobs alone,** with the address and the range that a list gives it, no
  labels but a kubelet's own, and nothing in other namespaces than `builds`.
- **Only pods of the namespace `builds` get to it,** and they to no other node. Nobody puts them there but the
  cluster's scheduler: not a pod that names its node, nor an account that may bind pods.
- **It has a small share of the API server,** and can't keep others from it. The build nodes have that
  share together, each with its own queues.

**What it can still read** is Kubernetes' to say, and more than its own jobs: the cluster's nodes and
services, for one.

They go in before the first machine joins, and again when the list changes:

```bash
kubectl create namespace builds
echo "build-000 203.0.113.20 198.18.4.0/24" > nodes.list   # name, address, range of its jobs
cluster/node walls nodes.list | kubectl apply -f -
cluster/node apart          # kube-proxy and Cilium leave the build nodes out
cluster/node apart --check  # and says which other DaemonSets don't
cluster/node apart kube-flannel/kube-flannel-ds   # one of those, once you know that it may
```

- **An upgrade by `kubeadm`** writes `kube-proxy` anew, so `apart` is run again after it.
- **A Deployment that tolerates every taint,** as an operator's may, can be tried on a build node again and
  again, and is refused there each time. `apart` doesn't look for those: they need a `nodeAffinity` of
  their own, `node-restriction.kubernetes.io/botforge-role` `NotIn` `builds`.

**All names start with `build-`,** or with what `PREFIX` says, and no other node's does. It is all that a
login is known by: the walls don't see a machine whose name starts otherwise.

**root on the machine can take the fence down.** So what is outside the machine has to have a firewall
too, for code that isn't yours:

| From | To | Port |
|------|----|------|
| the machine | the API server | its port, mostly 6443 |
| the machine | its resolver | 53 |
| the machine | the internet, but no address that the fence shuts | any |
| the control plane | the machine | 10250 |
| the admin | the machine | 22 |

And give the machine no role or login of the hoster's: its metadata address hands those to root.

## Joining

On the control plane, a token that is good for half an hour, and the hash of the cluster's CA:

```bash
kubeadm token create --ttl 30m --print-join-command
```

In the machine's cloud-init:

```yaml
#cloud-config
write_files:
- path: /etc/botforge-node/node.conf
  content: |
    name=build-000
    api=203.0.113.10:6443
    ca-cert-hash=sha256:...
    jobs=198.18.4.0/24
    cluster=10.244.0.0/16 10.96.0.0/12
    shut=203.0.113.10 203.0.113.11 203.0.113.20
- path: /etc/botforge-node/token
  permissions: "0600"
  content: abcdef.0123456789abcdef
```

| Key | |
|-----|---|
| `name` | the node's name |
| `api` | the API server, as `ADDRESS:PORT` |
| `ca-cert-hash` | the hash of the cluster's CA, as `kubeadm` prints it |
| `jobs` | a range for the jobs' addresses, used nowhere else |
| `cluster` | the ranges of the cluster's pods and services |
| `shut` | the cluster's other machines, this machine's own public address, and all else that no job is to reach. `none` if there is nothing: it has to be said |
| `open` | optional: single ports at addresses that are shut otherwise, as `ADDRESS:PORT`, such as a cache |
| `address` | optional: the node's address, if it isn't the one it reaches the API server from. The walls' list has the same |

A hoster's user data stays readable on the machine, and the token with it, so it is a short one.
Where the machine can be handed a systemd
credential, by the name `botforge-node.token`, that takes the place of the file.

The node has the taint `botforge/builds` from the start. Its label, which brings the jobs, is given on the control plane, as
a node can't give itself one of these. It is refused while any join token is good: whoever has one can
ask for a login under any node's name.

```bash
kubeadm token delete abcdef
cluster/node label build-000
```

If it doesn't join, `journalctl -u botforge-node` says what is missing. If it has joined and doesn't show up in
`kubectl get nodes`, `journalctl -u kubelet` says what the walls refused: mostly an address that isn't the
list's.

## The fence

The jobs are on a bridge of their own. The rules stand before the kubelet starts, and are put up again at
each start; without them the kubelet doesn't start. A job reaches the internet and the machine's
resolver, at port 53. It doesn't reach:

- the machine, or another job;
- the API server, the cluster's pods and services, and what is in `shut`;
- any private or link-local address, with the hosters' metadata services among them.

Nothing from outside reaches a job.

The runtime `kvm` is the usual one with `/dev/kvm`. In the cluster:

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: kvm
handler: kvm
```

A job:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: job
  namespace: builds
spec:
  runtimeClassName: kvm          # only for one that starts VMs
  nodeSelector:
    node-restriction.kubernetes.io/botforge-role: builds
  tolerations:
  - key: botforge/builds
    operator: Exists
    effect: NoSchedule
  hostUsers: false
  dnsPolicy: Default             # the cluster's own resolver is behind the fence
  automountServiceAccountToken: false
  enableServiceLinks: false
  restartPolicy: Never
  containers:
  - name: job
    image: docker.io/library/busybox:1.38.0
    command: [sh, -c, "ls -l /dev/kvm"]
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop: [ALL]
```

- **Without `automountServiceAccountToken: false` it never starts:** the machine may ask for no token of the
  cluster's, and waits for one.
- **Without `drop: [ALL]`** it can send raw packets, and pass itself off to the machine as its neighbour.
