# k8s-install

Single playbook that bootstraps a Kubernetes **v1.31** cluster on Ubuntu with
`kubeadm`, `containerd` and the Calico CNI.

## What it does

1. **System prep** – disables swap (now and on reboot), loads `br_netfilter` /
   `overlay`, sets the required `sysctl` parameters.
2. **Packages** – adds the `pkgs.k8s.io` v1.31 apt repo, installs `containerd`
   (systemd cgroups, pinned pause image), `kubelet`, `kubeadm`, `kubectl` and
   holds them.
3. **Control plane** – runs `kubeadm init` (skipped if already initialised) and
   resets it first if an existing install is unhealthy.
4. **kubeconfig** – copies `admin.conf` to `/root/.kube/config` and
   `/home/ubuntu/.kube/config` on the control plane.
5. **CNI** – applies the Calico v3.27.0 manifest.
6. **Workers** – generates a join token and joins workers; a worker that has a
   `kubelet.conf` but is not registered in the cluster is reset and re-joined.

The playbook is safe to re-run.

## Inventory

Edit [`inventory/hosts.ini`](inventory/hosts.ini). Groups used:

| Group | Purpose |
|-------|---------|
| `k8s_control_plane` | The control-plane node (first host is used for `kubeadm init`) |
| `k8s_workers` | Worker nodes |
| `k8s_cluster` | Parent group of both (the playbook targets this) |

Inventory hostnames are used as Kubernetes node names.

## Variables

Defined in the `vars:` section of
[`playbooks/k8s-install-1.31.yml`](playbooks/k8s-install-1.31.yml):

| Variable | Default | Description |
|----------|---------|-------------|
| `kubernetes_version` | `1.31.0-1.1` | apt package version of kubelet/kubeadm/kubectl |
| `pod_network_cidr` | `192.168.0.0/16` | Pod CIDR passed to `kubeadm init` (Calico default) |
| `pause_image` | `registry.k8s.io/pause:3.10` | Sandbox image for containerd |

Changing the minor version also requires updating the `v1.31` repo URLs in the
playbook.

## Usage

```bash
cd k8s-install
ansible all -m ping
ansible-playbook playbooks/k8s-install-1.31.yml
```

Verify from the control plane:

```bash
kubectl get nodes -o wide
kubectl get pods -A
```
