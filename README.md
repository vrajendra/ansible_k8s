# ansible_k8s

[![lint](https://github.com/vrajendra/ansible_k8s/actions/workflows/lint.yml/badge.svg)](https://github.com/vrajendra/ansible_k8s/actions/workflows/lint.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Ansible automation to **install** a Kubernetes cluster with `kubeadm` on Ubuntu
servers, and to perform a **rolling, HA-aware upgrade** of that cluster with
etcd snapshots and automatic rollback.

| Component | Path | What it does |
|-----------|------|--------------|
| Install   | [`k8s-install/`](k8s-install/) | Bootstraps a Kubernetes **v1.31** cluster (containerd, kubeadm, Calico CNI) and joins worker nodes. Self-heals failed control-plane / worker joins on re-run. |
| Upgrade   | [`k8s-upgrade/`](k8s-upgrade/) | Role-based rolling upgrade **v1.31 → v1.32**: preflight checks, etcd snapshot, first control plane with rollback, remaining control planes serially, workers in batches with drain/uncordon. |

## Repository layout

```text
.
├── k8s-install/
│   ├── ansible.cfg
│   ├── inventory/hosts.ini           # example inventory – edit for your hosts
│   └── playbooks/k8s-install-1.31.yml
├── k8s-upgrade/
│   ├── ansible.cfg
│   ├── inventory/hosts.ini           # example inventory – edit for your hosts
│   ├── playbooks/upgrade-ha-k8s.yml
│   └── roles/
│       ├── preflight/                # maintenance window + node health checks
│       ├── etcd_snapshot/            # etcd health check + snapshot
│       ├── control_plane/            # kubeadm upgrade apply / node
│       ├── worker/                   # drain, upgrade, uncordon
│       └── rollback/                 # repo switch, etcd restore, downgrade
├── .github/workflows/lint.yml        # yamllint + ansible syntax check
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Requirements

**Control machine** (where you run Ansible)

- Linux, macOS or WSL
- Python 3.9+ and [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/) (`ansible-core` 2.14+)
- SSH key-based access to every target node, with passwordless `sudo`

**Target nodes**

- Ubuntu 22.04 / 24.04 (other Debian-based releases may work but are untested)
- Control plane: ≥ 2 vCPU, ≥ 2 GB RAM; workers: ≥ 1 vCPU, ≥ 2 GB RAM
- Full network connectivity between nodes and outbound internet access
  (to `pkgs.k8s.io`, `registry.k8s.io` and GitHub for the Calico manifest)
- Unique hostname, MAC address and `product_uuid` per node

## Quick start

```bash
git clone https://github.com/vrajendra/ansible_k8s.git
cd ansible_k8s
```

### 1. Install a new cluster

```bash
cd k8s-install
vi inventory/hosts.ini                     # add your control plane + workers
ansible all -m ping                        # verify connectivity
ansible-playbook playbooks/k8s-install-1.31.yml
```

When it finishes, log in to the control plane and run `kubectl get nodes`.
See [`k8s-install/README.md`](k8s-install/README.md) for details and variables.

### 2. Upgrade an existing cluster

```bash
cd k8s-upgrade
vi inventory/hosts.ini                     # hostnames must match `kubectl get nodes`
ansible-playbook playbooks/upgrade-ha-k8s.yml
```

See [`k8s-upgrade/README.md`](k8s-upgrade/README.md) for the upgrade flow,
the maintenance window setting and rollback behaviour.

> **Run each playbook from inside its own directory** (`k8s-install/` or
> `k8s-upgrade/`) so that the local `ansible.cfg` – and therefore the right
> inventory and roles path – is picked up.

## Watch outs

- The playbooks run as root via `become` and make invasive changes (swap off,
  kernel modules, sysctl, package holds, `kubeadm reset` on broken nodes).
  Test on disposable VMs before pointing them at anything important.
- Kubernetes versions are pinned in the playbooks/role vars. To target other
  versions, update the version variables **and** the `pkgs.k8s.io` repository
  URLs (`v1.31` / `v1.32`) used in the tasks.

## Contributing

Issues and pull requests are welcome – see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Released under the [MIT License](LICENSE).
