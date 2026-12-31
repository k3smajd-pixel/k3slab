# MX1 K3s Lab

A single-node Kubernetes lab on MX Linux: K3s, Cilium (CNI, kube-proxy replacement, Gateway API, Hubble), Flux CD and Ansible.

Configuration lives in Git. Data, backups and runtime secrets stay on the host's HDD (`/srv/k3s`), never in Git.

**Current step:** 7 of 20, documentation. Steps 1–6 (storage test, GitOps audit, clean reconciliation) are done. See [docs/roadmap.md](docs/roadmap.md).

## At a glance

| | |
|---|---|
| Host | `mx1`, MX Linux 25.3 (Debian 13), live root overlay in RAM |
| Data disk | `/srv/k3s`, XFS on `/dev/sda1` (label `K3S-DATA`) |
| Kubernetes | K3s v1.36.8+k3s1, single node |
| Network | Cilium 1.20.6, VXLAN, kube-proxy replacement |
| Ingress | Cilium Gateway API (HTTP :80) at `192.168.1.106` |
| Observability | Hubble UI at `http://hubble.lab/` |
| GitOps | Flux v2.10.2, from `cluster/clusters/mx1` |
| Host automation | Ansible 2.19.11, local connection |

## Who manages what

| Owner | Scope |
|---|---|
| **Git (GitHub)** | All configuration: Ansible roles, Flux manifests, Helm values |
| **HDD (`/srv/k3s`)** | K3s state, volumes, offline assets, backups, SSH runtime files |
| **Ansible** | The host: mount check, kernel modules, sysctls, UFW, K3s binary/config/service, first Cilium install |
| **Flux** | Everything in Kubernetes, including Flux itself and later Cilium upgrades |
| **USB** | The original MX copy: read-only, never modified |

## Repository layout

```text
ansible/                      host automation (run on mx1)
  site.yml                    inspect host, then host_prepare -> k3s_server -> cilium_bootstrap
  roles/
cluster/                      everything Flux applies
  clusters/mx1/               Flux entry point (flux bootstrap --path)
    flux-system/              Flux's own components and sync config
    infrastructure.yaml       -> cluster/infrastructure
    apps.yaml                 -> cluster/apps (waits for infrastructure)
  infrastructure/
    gateway-api/              vendored Gateway API v1.6.3 standard CRDs
    cilium/                   HelmRelease + values.yaml
    gateway/                  Gateway + Hubble HTTPRoute
  apps/
    storage-test/             PVC test; kept until backups exist
docs/
```

## Documentation

| Document | Contents |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Hardware, storage, network, K3s, Cilium, Gateway, Flux tree |
| [docs/operations.md](docs/operations.md) | Shell setup after reboot, change workflow, status checks |
| [docs/rebuild.md](docs/rebuild.md) | Rebuilding the cluster on a fresh host (draft, untested) |
| [docs/decisions.md](docs/decisions.md) | Why things are configured the way they are |
| [docs/roadmap.md](docs/roadmap.md) | The 20-step plan, status and known limitations |

## Rules

1. Git is the source of truth. Do not hand-edit resources Flux manages; it reverts them.
2. Secrets, private keys and data never go in Git.
3. Persistent things go on the HDD, not on the live root filesystem.
4. Prefer ClusterIP services behind the Gateway over NodePorts.
5. Look at the current state before changing it; verify after.
6. A backup only counts once a restore has been tested.
