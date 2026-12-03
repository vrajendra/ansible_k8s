# k8s-upgrade

Role-based rolling upgrade of a kubeadm cluster from **v1.31 to v1.32**, built
for HA control planes and large worker pools. Works in a lab (1 control plane +
2 workers) as well as in production (3 control planes + many workers).

## Features

- Preflight checks: maintenance window and node readiness
- etcd health check and snapshot before anything changes
- First control plane upgraded with **automatic rollback** on failure
- Remaining control planes upgraded one at a time
- Workers drained, upgraded and uncordoned in batches (default 5)
- Optional rollback of a failed worker

## Upgrade flow

```text
playbooks/upgrade-ha-k8s.yml
 1. preflight       (control planes)  maintenance window, all nodes Ready, add v1.32 repo
 2. etcd_snapshot   (control planes)  etcd endpoint health, snapshot to etcd_snapshot_dir
 3. control_plane   (first CP)        kubeadm upgrade apply  ── on failure ──> rollback
 4. control_plane   (other CPs)       kubeadm upgrade node, serial: 1
 5. worker          (workers)         drain → kubeadm upgrade node → kubelet → uncordon
                                      serial: worker_batch_size ── on failure ──> rollback
```

## Roles

| Role | Description |
|------|-------------|
| `preflight` | Asserts the current hour is inside the maintenance window and no node is `NotReady` |
| `etcd_snapshot` | Checks etcd health and saves a snapshot (`etcd-backup-<epoch>.db`) |
| `control_plane` | Upgrades kubeadm, runs `kubeadm upgrade apply` (first CP) or `kubeadm upgrade node`, then kubelet/kubectl |
| `worker` | Drains the node, switches repo, upgrades kubeadm/kubelet, waits for `Ready`, uncordons |
| `rollback` | Switches back to the v1.31 repo, restores the etcd snapshot, downgrades packages |

## Inventory

Edit [`inventory/hosts.ini`](inventory/hosts.ini):

```ini
[kube_control_plane]
cp1 ansible_host=10.0.0.10
cp2 ansible_host=10.0.0.20
cp3 ansible_host=10.0.0.30

[kube_workers]
worker1 ansible_host=10.0.0.11
worker2 ansible_host=10.0.0.12
```

> **Inventory hostnames must match the Kubernetes node names** shown by
> `kubectl get nodes`; they are used for `kubectl drain` / `uncordon`.
> The first host in `kube_control_plane` is the one upgraded with rollback.

## Variables

| Variable | Default | Defined in | Description |
|----------|---------|------------|-------------|
| `target_version` | `1.32.0-1.1` | `roles/control_plane/vars`, `roles/worker/vars` | apt package version to upgrade to |
| `k8s_version` | `1.32.0` | `roles/control_plane/vars` | Version passed to `kubeadm upgrade apply` |
| `previous_version` | `1.31.0-1.1` | `roles/rollback/vars` | apt package version to roll back to |
| `etcd_snapshot_dir` | `/root` | `roles/etcd_snapshot/vars`, `roles/rollback/vars` | Where etcd snapshots are written / read |
| `upgrade_start_hour` / `upgrade_end_hour` | `12` / `17` | `roles/preflight/vars` | Maintenance window (node local time, 24h) |
| `worker_batch_size` | `5` | `roles/worker/vars` | Number of workers upgraded in parallel |

To upgrade to a different minor version, update the variables above **and**
the `pkgs.k8s.io` repo URLs (`v1.32` / `v1.31`) in
`playbooks/upgrade-ha-k8s.yml`, `roles/worker/tasks/main.yml` and
`roles/rollback/tasks/rollback_repo.yml`. Kubernetes only supports upgrading
one minor version at a time.

## Usage

```bash
cd k8s-upgrade
ansible-playbook playbooks/upgrade-ha-k8s.yml
```

Upgrade only the workers (e.g. after a partial run):

```bash
ansible-playbook playbooks/upgrade-ha-k8s.yml --limit kube_workers
```

## Requirements on the control-plane nodes

- `kubectl` configured for root (`/root/.kube/config`) – set up by `k8s-install`
- `etcdctl` installed (used by the `etcd_snapshot` and `rollback` roles)
